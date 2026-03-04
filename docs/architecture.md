# Architecture: Infrastructure Automation for HCP Agent Deployments

**Version:** 1.0
**Date:** 2025-11-27

## Executive Summaries

### VMware Integration with HCP Agent Deployments

The VMware HCP Agent Companion provides seamless integration between Red Hat's Hosted Control Planes (HCP) and VMware vSphere infrastructure. It automatically provisions bare-metal-style virtual machines in vSphere, attaches Agent ISOs for bootstrapping, and orchestrates the complete lifecycle from VM creation through Kubernetes node registration. By monitoring NodePool replica counts and intelligently matching Agents to VMs via hardware identifiers (UUID/SerialNumber), the system maintains desired cluster capacity while enforcing resource limits and providing real-time capacity planning insights. This eliminates manual VM provisioning, enables GitOps-driven infrastructure management, and provides a declarative, Kubernetes-native approach to managing vSphere-backed HCP worker nodes with automatic cleanup and ownership tracking for safe multi-tenant operations.

### Using This Repository as a Platform Integration Pattern

This repository serves as a reference architecture for building infrastructure automation controllers that integrate any hosting platform with Red Hat's HCP Agent-based installation workflow. The pattern abstracts infrastructure provisioning into a pluggable controller that implements a common interface: create infrastructure instances (VMs, bare metal servers, cloud instances), attach Agent ISOs, track hardware identifiers, and manage lifecycle through Kubernetes-native finalizers and labels. By studying the VMwareNodePoolTemplate controller, infrastructure teams can replicate this pattern for AWS, Azure, GCP, OpenStack, bare metal provisioning systems, or any platform capable of creating compute instances with ISO mounting. The key abstractions—resource monitoring, capacity estimation, agent-to-infrastructure matching, and declarative scaling—are platform-agnostic and can be adapted by replacing the vSphere API calls with provider-specific SDKs while maintaining the same Kubernetes CRD structure and reconciliation patterns demonstrated here.

## Table of Contents

1. [Overview](#overview)
2. [Architecture Principles](#architecture-principles)
3. [CRD Relationships](#crd-relationships)
4. [Lifecycle Management](#lifecycle-management)
5. [Controller Reconciliation Loop](#controller-reconciliation-loop)
6. [Finalizers and Ownership](#finalizers-and-ownership)
7. [Labels and Tagging Strategy](#labels-and-tagging-strategy)
8. [Abstraction for Other Platforms](#abstraction-for-other-platforms)
9. [Flow Diagrams](#flow-diagrams)
10. [Implementation Checklist](#implementation-checklist)

---

## Overview

### What is HCP Agent-Based Installation?

Red Hat's Hosted Control Planes (HCP) uses an Agent-based installation model where:

1. **Control plane** runs in a hosting cluster (management cluster)
2. **Worker nodes** boot from Agent ISOs that discover hardware and register as Agents
3. **NodePool** resources define desired worker node capacity
4. **Agent Installer** matches available Agents to NodePools and installs OpenShift

### The Infrastructure Gap

Agent-based installation requires infrastructure (VMs, bare metal, cloud instances) to exist and boot the Agent ISO. The infrastructure must:

- Exist before the Agent can register
- Have the Agent ISO attached (virtual CD-ROM, network boot, etc.)
- Report hardware identifiers (UUID, serial number, DMI info)
- Be cleaned up when no longer needed

**This repository fills that gap for VMware vSphere.**

### Design Philosophy

1. **Declarative:** Infrastructure expressed as Kubernetes resources
2. **GitOps-friendly:** Everything is a manifest that can be versioned
3. **Safe:** Ownership tracking prevents accidental deletion of unmanaged resources
4. **Observable:** Status fields provide real-time visibility into infrastructure state
5. **Portable:** Pattern can be adapted to any infrastructure platform

---

## Architecture Principles

### 1. Separation of Concerns

```
┌─────────────────────────────────────────────────────────────┐
│                    Management Cluster                        │
│                                                               │
│  ┌──────────────┐      ┌──────────────────────────┐         │
│  │  NodePool    │─────▶│ VMwareNodePoolTemplate   │         │
│  │ (HyperShift) │      │  (Infrastructure Layer)  │         │
│  └──────────────┘      └──────────┬───────────────┘         │
│                                   │                           │
│                                   │ Creates & Manages         │
│                                   ▼                           │
│                        ┌──────────────────────┐              │
│                        │   VMs in vSphere     │              │
│                        │  (Infrastructure)    │              │
│                        └──────────┬───────────┘              │
│                                   │                           │
│                                   │ Boots & Registers         │
│                                   ▼                           │
│  ┌──────────────┐      ┌──────────────────────┐             │
│  │    Agent     │◀─────│   Agent ISO          │             │
│  │  (Discovered)│      │  (Bootstrapping)     │             │
│  └──────────────┘      └──────────────────────┘             │
└─────────────────────────────────────────────────────────────┘
```

**Layers:**

1. **Orchestration Layer:** NodePool (defines desired state)
2. **Infrastructure Layer:** VMwareNodePoolTemplate (provisions resources)
3. **Discovery Layer:** Agent ISO (hardware discovery and registration)
4. **Installation Layer:** Agent Installer (OS installation)

### 2. Kubernetes-Native Pattern

- **CRDs:** Infrastructure is defined as Kubernetes resources
- **Controllers:** Reconcile actual state to match desired state
- **Finalizers:** Ensure cleanup before deletion
- **Labels:** Associate related resources
- **Conditions:** Communicate status to users

### 3. Platform Abstraction

The core pattern is platform-agnostic:

```go
type InfrastructureProvider interface {
    // Create infrastructure instance (VM, server, cloud instance)
    CreateInstance(ctx context.Context, spec InstanceSpec) (Instance, error)

    // Attach Agent ISO to instance
    AttachISO(ctx context.Context, instance Instance, isoPath string) error

    // Get instance hardware identifiers (for Agent matching)
    GetHardwareIdentifiers(ctx context.Context, instance Instance) (Identifiers, error)

    // Delete infrastructure instance
    DeleteInstance(ctx context.Context, instance Instance) error

    // Get resource utilization (for capacity planning)
    GetUtilization(ctx context.Context) (Utilization, error)
}
```

**VMware implementation** uses vSphere API to create VMs, attach ISOs, and track UUIDs.

**Other platforms** would implement the same interface with their provider SDK (AWS EC2, Azure Compute, etc.).

---

## CRD Relationships

### CRD Overview

```yaml
# External CRDs (from other projects)
NodePool (hypershift.openshift.io/v1beta1)
  └─ Defines desired worker node count
  └─ References Agent resources

Agent (agent-install.openshift.io/v1beta1)
  └─ Represents discovered hardware
  └─ Bound to NodePool when matched

# This Repository's CRDs
VMwareNodePoolTemplate (vmware.hcp.open-cluster-management.io/v1alpha1)
  └─ Infrastructure provisioning spec
  └─ References NodePool
  └─ Creates VMs
  └─ Manages Agents
```

### Detailed Relationship Diagram

```
┌────────────────────────────────────────────────────────────────┐
│                         User Intent                             │
│                                                                  │
│  apiVersion: hypershift.openshift.io/v1beta1                   │
│  kind: NodePool                                                 │
│  metadata:                                                      │
│    name: my-cluster-workers                                     │
│  spec:                                                          │
│    replicas: 5           ◄──── Desired worker count            │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 │ Referenced by
                 ▼
┌────────────────────────────────────────────────────────────────┐
│              Infrastructure Provisioning                        │
│                                                                  │
│  apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1    │
│  kind: VMwareNodePoolTemplate                                   │
│  metadata:                                                      │
│    name: workers-vmware                                         │
│  spec:                                                          │
│    nodePoolRef:                                                 │
│      name: my-cluster-workers  ◄──── References NodePool       │
│    vmTemplate:                                                  │
│      numCPUs: 8                                                 │
│      memoryMB: 16384                                            │
│      diskSizeGB: 120                                            │
│    quota:                                                       │
│      maxVms: 50                                                 │
│      softMaxVms: 40                                             │
│    agentISO:                                                    │
│      type: url                                                  │
│      url: https://assisted-service/agent.iso                    │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 │ Creates & Owns
                 ▼
┌────────────────────────────────────────────────────────────────┐
│                   Infrastructure Instances                      │
│                                                                  │
│  VM: workers-vmware-n01 (UUID: 421234...)                      │
│    ├─ Owner Tag: default/workers-vmware                        │
│    ├─ Agent ISO: attached as CD-ROM                            │
│    └─ Status: PoweredOn                                        │
│                                                                  │
│  VM: workers-vmware-n02 (UUID: 421235...)                      │
│    ├─ Owner Tag: default/workers-vmware                        │
│    ├─ Agent ISO: attached as CD-ROM                            │
│    └─ Status: PoweredOn                                        │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 │ Boots and Registers
                 ▼
┌────────────────────────────────────────────────────────────────┐
│                   Discovered Hardware                           │
│                                                                  │
│  apiVersion: agent-install.openshift.io/v1beta1                │
│  kind: Agent                                                    │
│  metadata:                                                      │
│    name: agent-421234-abcd                                      │
│    labels:                                                      │
│      nodepool: my-cluster-workers  ◄──── Applied by Template   │
│    finalizers:                                                  │
│      - vmware.hcp/cleanup  ◄──── Ensures VM cleanup            │
│    annotations:                                                 │
│      vmware.hcp/vm-uuid: "421234..."                           │
│      vmware.hcp/template: "default/workers-vmware"              │
│  spec:                                                          │
│    approved: true                                               │
│  status:                                                        │
│    inventory:                                                   │
│      systemVendor:                                              │
│        uuid: "421234..."  ◄──── Matches VM UUID                │
└────────────────────────────────────────────────────────────────┘
```

### Key Relationships

1. **NodePool → VMwareNodePoolTemplate**
   - **Relationship:** Template references NodePool via `spec.nodePoolRef`
   - **Purpose:** Template reads `NodePool.spec.replicas` to determine how many VMs to create
   - **Direction:** One-way reference (Template watches NodePool)

2. **VMwareNodePoolTemplate → VMs (vSphere)**
   - **Relationship:** Template creates and owns VMs
   - **Purpose:** Provision infrastructure instances
   - **Ownership:** VMs tagged with `guestinfo.vmware-hcp.template = namespace/name`
   - **Direction:** Template manages VM lifecycle

3. **VMs → Agents**
   - **Relationship:** VMs boot Agent ISO and register as Agent resources
   - **Purpose:** Hardware discovery and registration
   - **Matching:** Agent's `status.inventory.systemVendor.uuid` matches VM's UUID
   - **Direction:** VM presence causes Agent creation (external process)

4. **VMwareNodePoolTemplate → Agents**
   - **Relationship:** Template labels and manages Agents
   - **Purpose:** Associate Agents with NodePool, ensure cleanup
   - **Management:**
     - Applies labels (`nodepool: my-cluster-workers`)
     - Adds finalizers (`vmware.hcp/cleanup`)
     - Adds annotations (VM UUID, template reference)
   - **Direction:** Template owns Agent lifecycle (via finalizers)

5. **Agents → NodePool**
   - **Relationship:** Agents bound to NodePool when labels match
   - **Purpose:** Agent Installer uses this to install OS
   - **Matching:** `Agent.metadata.labels.nodepool == NodePool.metadata.name`
   - **Direction:** NodePool selects Agents (external controller)

---

## Lifecycle Management

### Complete Lifecycle Flow

```
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: CREATION (Scale Up)                                    │
└─────────────────────────────────────────────────────────────────┘

1. User creates NodePool (replicas: 5)
   └─ NodePool controller creates resource

2. User creates VMwareNodePoolTemplate
   └─ References NodePool
   └─ Reconciler starts

3. Template reconciler:
   a. Reads NodePool.spec.replicas (5)
   b. Counts existing VMs (0)
   c. Calculates diff (5 - 0 = 5)
   d. Checks MaxVMs limit (50) ✓
   e. Prepares Agent ISO
   f. Creates 5 VMs in vSphere
      ├─ Tags with ownership
      ├─ Attaches Agent ISO
      └─ Powers on

4. VMs boot Agent ISO:
   a. Agent discovers hardware (UUID, network, disks)
   b. Registers as Agent resource in Kubernetes
   c. Agent has UUID: "421234..."

5. Template reconciler (agent loop):
   a. Finds Agents by UUID matching VMs
   b. Applies labels: nodepool=my-cluster-workers
   c. Adds finalizer: vmware.hcp/cleanup
   d. Adds annotations: VM UUID, template reference
   e. Sets approved: true
   f. Sets hostname

6. NodePool controller (external):
   a. Finds Agents with matching labels
   b. Binds Agents to NodePool
   c. Agent Installer installs OpenShift

7. Node joins cluster
   └─ Worker capacity increased ✓

┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: STEADY STATE                                           │
└─────────────────────────────────────────────────────────────────┘

- Template reconciler runs periodically:
  ├─ Validates NodePool replicas match VM count
  ├─ Polls vSphere for resource utilization
  ├─ Updates EstimatedVMCapacity
  ├─ Checks SoftMaxVMs warnings
  └─ Updates status conditions

- Resource utilization monitoring:
  ├─ Datastore capacity
  ├─ CPU/Memory availability
  ├─ Soft limit warnings
  └─ Capacity planning metrics

┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: SCALING (Scale Down)                                   │
└─────────────────────────────────────────────────────────────────┘

1. User updates NodePool (replicas: 5 → 3)

2. NodePool controller (external):
   a. Marks 2 Agents as "Unbinding"
   b. Drains nodes
   c. Deletes Agent resources

3. Agent deletion triggers finalizer:
   a. Template's finalizer intercepts deletion
   b. Reads annotations to find VM UUID
   c. Connects to vSphere
   d. Powers off VM
   e. Deletes VM from vSphere
   f. Removes finalizer
   g. Agent deletion completes

4. Template reconciler:
   a. Refreshes VM count (3)
   b. Matches NodePool replicas ✓
   c. Updates status

┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: CLEANUP (Template Deletion)                            │
└─────────────────────────────────────────────────────────────────┘

1. User deletes VMwareNodePoolTemplate

2. Kubernetes adds deletion timestamp

3. Template finalizer runs:
   a. Lists all VMs with ownership tag
   b. Powers off each VM
   c. Deletes each VM from vSphere
   d. Finds all Agents with template annotation
   e. Removes finalizers from Agents
   f. Deletes Agents
   g. Removes finalizer from credential Secret
   h. Removes finalizer from Template

4. Template deletion completes
   └─ All infrastructure cleaned up ✓
```

---

## Controller Reconciliation Loop

### Main Reconciliation Function

The VMwareNodePoolTemplate controller uses a standard Kubernetes controller pattern with multiple reconciliation sub-functions:

```go
func (r *VMwareNodePoolTemplateReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // 1. FETCH: Get the VMwareNodePoolTemplate resource
    template := &vmwarev1alpha1.VMwareNodePoolTemplate{}
    if err := r.Get(ctx, req.NamespacedName, template); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }

    // 2. FINALIZER: Handle deletion (cleanup infrastructure)
    if !template.DeletionTimestamp.IsZero() {
        return r.handleFinalization(ctx, template)
    }

    // 3. ENSURE FINALIZER: Add finalizer if missing
    if !controllerutil.ContainsFinalizer(template, finalizerName) {
        controllerutil.AddFinalizer(template, finalizerName)
        return ctrl.Result{Requeue: true}, r.Update(ctx, template)
    }

    // 4. VSPHERE CONNECTION: Connect to vSphere
    vClient, err := r.connectToVSphere(ctx, template)
    if err != nil {
        // Set condition and requeue
        return ctrl.Result{RequeueAfter: 30*time.Second}, err
    }
    defer vClient.Close()

    // 5. RESOURCE VALIDATION & POLLING: Check vSphere resources
    if err := r.pollResourceUtilization(ctx, vClient, template); err != nil {
        // Log but don't fail reconciliation
    }

    // 6. NODEPOOL REPLICAS: Determine desired VM count
    desiredReplicas, err := r.getDesiredReplicas(ctx, template)
    if err != nil {
        return ctrl.Result{RequeueAfter: 30*time.Second}, err
    }
    template.Status.DesiredReplicas = desiredReplicas

    // 7. VM RECONCILIATION: Create/delete VMs to match desired state
    if err := r.reconcileVMs(ctx, vClient, template); err != nil {
        return ctrl.Result{RequeueAfter: 30*time.Second}, err
    }

    // 8. AGENT RECONCILIATION: Label and manage Agents
    if err := r.reconcileAgents(ctx, vClient, template); err != nil {
        // Log but don't fail - agents may not exist yet
    }

    // 9. STATUS UPDATE: Update template status
    if err := r.Status().Update(ctx, template); err != nil {
        return ctrl.Result{}, err
    }

    // 10. REQUEUE: Schedule next reconciliation
    return ctrl.Result{RequeueAfter: 1*time.Minute}, nil
}
```

### Reconciliation Sub-Functions

#### 1. **handleFinalization** (Deletion)

```
When template is deleted:
├─ List all VMs with ownership tag matching template
├─ For each VM:
│  ├─ Power off VM
│  └─ Delete VM from vSphere
├─ List all Agents with template annotation
├─ For each Agent:
│  ├─ Remove finalizer
│  └─ Delete Agent
├─ Remove finalizer from credential Secret
└─ Remove finalizer from Template (allows deletion)
```

**Safety:** Only deletes resources with explicit ownership tags/annotations.

#### 2. **reconcileVMs** (VM Lifecycle)

```
Determine desired state:
├─ Get desired replicas from NodePool (or spec.replicas in test mode)
├─ List current VMs in vSphere (filtered by ownership tag)
├─ Calculate diff (desired - current)
│
├─ If diff > 0 (scale up):
│  ├─ Check MaxVMs hard limit
│  ├─ Adjust diff if would exceed limit
│  ├─ Prepare Agent ISO (upload if needed)
│  ├─ For each VM to create:
│  │  ├─ Generate unique name (workers-n01, workers-n02, ...)
│  │  ├─ Create VM in vSphere with ownership tag
│  │  ├─ Attach Agent ISO
│  │  └─ Power on VM
│  └─ Update status
│
└─ If diff < 0 (scale down):
   ├─ Wait for NodePool to unbind Agents
   ├─ Agent deletion triggers finalizer
   └─ Finalizer deletes corresponding VM
```

**Key Logic:**

- **Ownership tags:** `guestinfo.vmware-hcp.template = namespace/name`
- **Safety:** Never deletes VMs without ownership tag
- **Idempotent:** Rerunning creates same state

#### 3. **reconcileAgents** (Agent Management)

```
Find Agents that match VMs:
├─ List all Agents in namespace
├─ For each Agent:
│  ├─ Extract UUID from agent.status.inventory.systemVendor.uuid
│  ├─ Extract SerialNumber from agent.status.inventory.systemVendor.serialNumber
│  ├─ Match against VM UUIDs in template.status.vmStatus
│  │
│  ├─ If match found:
│  │  ├─ Check if labels are correct
│  │  ├─ If not, apply AgentLabelSelector labels
│  │  ├─ Check if finalizer exists
│  │  ├─ If not, add vmware.hcp/cleanup finalizer
│  │  ├─ Check if annotations exist
│  │  ├─ If not, add VM UUID and template reference
│  │  ├─ Set approved: true
│  │  ├─ Set hostname from VM name
│  │  └─ Update Agent
│  │
│  └─ If Agent has Unbinding condition:
│     ├─ Remove finalizer
│     └─ Delete Agent (triggers VM cleanup)
```

**Key Logic:**

- **Matching:** UUID or SerialNumber (flexible for different environments)
- **Labels:** Allow NodePool to select Agents
- **Finalizers:** Ensure VMs are deleted when Agent is deleted
- **Annotations:** Store metadata for cleanup

#### 4. **pollResourceUtilization** (Capacity Planning)

```
Query vSphere:
├─ Get datastore capacity (total, used, free)
├─ Get cluster/resource pool capacity (CPU, memory)
├─ Calculate EstimatedVMCapacity:
│  ├─ Storage capacity = freeSpace / diskSizeGB
│  ├─ CPU capacity = availableCPU / (numCPUs * 2000MHz)
│  ├─ Memory capacity = availableMemory / memoryMB
│  └─ Return minimum(storage, CPU, memory)
│
├─ Check SoftMaxVMs:
│  └─ If EstimatedVMCapacity < SoftMaxVMs:
│     └─ Set SoftLimitExceeded = true
│
├─ Update status.resourceUtilization
├─ Set ResourcesAvailable condition
└─ Record Prometheus metrics
```

**Scheduling:**

- Event-driven: Template created/updated
- Periodic: Every `resourcePollingInterval` (default 5 minutes)

---

## Finalizers and Ownership

### Finalizer Strategy

Finalizers prevent resource deletion until cleanup is complete. This repository uses three types:

#### 1. **Template Finalizer** (`vmware.hcp.open-cluster-management.io/finalizer`)

**Purpose:** Clean up all infrastructure when template is deleted

**Location:** `VMwareNodePoolTemplate.metadata.finalizers`

**Cleanup Actions:**
```go
// When template is deleted:
1. List all VMs with ownership tag = "namespace/template-name"
2. For each VM:
   - Power off VM
   - Delete VM from vSphere
3. List all Agents with annotation "vmware.hcp/template" = "namespace/template-name"
4. For each Agent:
   - Remove finalizer
   - Delete Agent resource
5. Remove finalizer from vSphere credential Secret
6. Remove finalizer from Template (deletion proceeds)
```

**Safety:** Only affects resources with explicit ownership markers

#### 2. **Agent Finalizer** (`vmware.hcp.open-cluster-management.io/cleanup`)

**Purpose:** Delete VM when Agent is deleted (scale down)

**Location:** `Agent.metadata.finalizers`

**Cleanup Actions:**
```go
// When Agent is deleted (e.g., NodePool scales down):
1. Read annotations from Agent:
   - vmware.hcp/vm-uuid: "421234..."
   - vmware.hcp/template: "namespace/template-name"
   - vmware.hcp/datacenter: "DC1"
   - vmware.hcp/credential: "vsphere-credentials"
2. Connect to vSphere using credential
3. Find VM by UUID
4. Power off VM
5. Delete VM from vSphere
6. Remove finalizer from Agent (deletion proceeds)
```

**Integration:** Triggered by NodePool scale-down (external controller)

#### 3. **Secret Finalizer** (`vmware.hcp.open-cluster-management.io/secret-cleanup`)

**Purpose:** Prevent credential deletion while VMs exist

**Location:** `Secret.metadata.finalizers` (vSphere credentials)

**Cleanup Actions:**
```go
// When Secret is deleted:
1. Check if any VMwareNodePoolTemplates reference this Secret
2. If yes: Refuse deletion (finalizer stays)
3. If no: Remove finalizer (deletion proceeds)
```

**Protection:** Prevents breaking running infrastructure

### Ownership Tracking

#### VM Ownership Tags (vSphere ExtraConfig)

VMs are tagged with ownership information for safe management:

```yaml
# VM ExtraConfig (vSphere)
guestinfo.vmware-hcp.template: "default/workers-vmware"  # REQUIRED
guestinfo.vmware-hcp.created-at: "2025-11-27T10:00:00Z"
```

**Enforcement:**
```go
// When listing VMs:
expectedOwner := fmt.Sprintf("%s/%s", template.Namespace, template.Name)
vmOwner := GetVMTag(vmInfo, "template")

if vmOwner == "" {
    // VM has no ownership tag - REFUSE to manage
    log.Warning("VM has no ownership tag - skipping")
    continue
}

if vmOwner != expectedOwner {
    // VM belongs to different template - REFUSE to manage
    log.Warning("VM ownership mismatch - skipping")
    continue
}

// Ownership validated - safe to manage
```

**Benefits:**
- Prevents accidental adoption of unmanaged VMs
- Enables multi-tenant deployments (multiple templates in same vSphere)
- Provides audit trail

#### Agent Ownership Annotations

Agents store metadata for cleanup:

```yaml
# Agent annotations
metadata:
  annotations:
    vmware.hcp/vm-uuid: "421234-abcd-5678-efgh"
    vmware.hcp/vm-name: "workers-vmware-n01"
    vmware.hcp/template: "default/workers-vmware"
    vmware.hcp/datacenter: "DC1"
    vmware.hcp/credential: "vsphere-credentials"
```

**Usage:**
- Agent finalizer reads these to find and delete VMs
- Decouples Agent from Template (Agent can be deleted independently)

---

## Labels and Tagging Strategy

### Label Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                    Label Categories                          │
└─────────────────────────────────────────────────────────────┘

1. Management Labels (Applied by controller)
   ├─ vmware.hcp.open-cluster-management.io/managed: "true"
   └─ vmware.hcp.open-cluster-management.io/template: "workers-vmware"

2. Association Labels (For NodePool binding)
   └─ nodepool: "my-cluster-workers"  ◄─ From spec.agentLabelSelector

3. User-Defined Labels (Custom)
   ├─ environment: "production"
   ├─ region: "us-east"
   └─ team: "platform-engineering"
```

### Label Application Flow

```yaml
# 1. User defines labels in Template
apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1
kind: VMwareNodePoolTemplate
metadata:
  name: workers-vmware
spec:
  nodePoolRef:
    name: my-cluster-workers
  agentLabelSelector:
    nodepool: "my-cluster-workers"    # Required for NodePool matching
    environment: "production"         # Custom
    region: "us-east"                 # Custom

# 2. Controller applies to Agents
# When Agent is discovered, controller applies:
apiVersion: agent-install.openshift.io/v1beta1
kind: Agent
metadata:
  name: agent-421234-abcd
  labels:
    # Management labels (auto-added)
    vmware.hcp.open-cluster-management.io/managed: "true"
    vmware.hcp.open-cluster-management.io/template: "workers-vmware"

    # User-defined labels (from agentLabelSelector)
    nodepool: "my-cluster-workers"
    environment: "production"
    region: "us-east"

# 3. NodePool selects Agents by label
apiVersion: hypershift.openshift.io/v1beta1
kind: NodePool
metadata:
  name: my-cluster-workers
spec:
  clusterName: my-cluster
  replicas: 5
  management:
    autoRepair: true
  platform:
    type: Agent
    agent:
      agentLabelSelector:
        matchLabels:
          nodepool: "my-cluster-workers"  # Matches Agent label
```

### Label Update Strategy

**Idempotent Updates:**
```go
func (r *Reconciler) ensureAgentLabels(agent *Agent, template *Template) bool {
    needsUpdate := false

    // Start with management labels
    desiredLabels := map[string]string{
        "vmware.hcp.open-cluster-management.io/managed": "true",
        "vmware.hcp.open-cluster-management.io/template": template.Name,
    }

    // Add user-defined labels
    for k, v := range template.Spec.AgentLabelSelector {
        desiredLabels[k] = v
    }

    // Merge with existing labels (preserve non-managed labels)
    if agent.Labels == nil {
        agent.Labels = make(map[string]string)
    }

    for k, v := range desiredLabels {
        if agent.Labels[k] != v {
            agent.Labels[k] = v
            needsUpdate = true
        }
    }

    return needsUpdate
}
```

**Benefits:**
- Preserves labels added by other controllers
- Only updates when needed (reduces API calls)
- Deterministic (same input always produces same output)

---

## Abstraction for Other Platforms

### Platform-Agnostic Interface

The core pattern can be abstracted into a platform-agnostic interface:

```go
// pkg/infrastructure/provider.go

// Provider interface for infrastructure platforms
type Provider interface {
    // Instance management
    CreateInstance(ctx context.Context, spec InstanceSpec) (*Instance, error)
    DeleteInstance(ctx context.Context, instanceID string) error
    ListInstances(ctx context.Context, filter InstanceFilter) ([]*Instance, error)
    GetInstance(ctx context.Context, instanceID string) (*Instance, error)

    // ISO/Boot management
    PrepareBootMedia(ctx context.Context, isoURL string) (string, error)
    AttachBootMedia(ctx context.Context, instanceID string, mediaPath string) error

    // Hardware identification (for Agent matching)
    GetHardwareIdentifiers(ctx context.Context, instanceID string) (*HardwareIdentifiers, error)

    // Resource monitoring (for capacity planning)
    GetResourceUtilization(ctx context.Context) (*ResourceUtilization, error)

    // Ownership tracking
    SetOwnershipTags(ctx context.Context, instanceID string, tags map[string]string) error
    GetOwnershipTags(ctx context.Context, instanceID string) (map[string]string, error)
}

// Common types
type InstanceSpec struct {
    Name            string
    CPUs            int
    MemoryMB        int64
    DiskSizeGB      int64
    Network         string
    BootMedia       string
    Tags            map[string]string
}

type Instance struct {
    ID              string
    Name            string
    State           string  // "running", "stopped", "pending"
    HardwareID      HardwareIdentifiers
    Tags            map[string]string
}

type HardwareIdentifiers struct {
    UUID         string  // Primary identifier
    SerialNumber string  // Secondary identifier
    MACAddress   string  // Tertiary identifier
}

type ResourceUtilization struct {
    TotalCPUs       int64
    AvailableCPUs   int64
    TotalMemoryMB   int64
    AvailableMemoryMB int64
    TotalStorageGB  int64
    AvailableStorageGB int64
    EstimatedCapacity int32
}
```

### Platform Implementations

#### VMware vSphere (Current Implementation)

```go
// pkg/infrastructure/vmware/provider.go

type VMwareProvider struct {
    client *govmomi.Client
    config VMwareConfig
}

func (p *VMwareProvider) CreateInstance(ctx context.Context, spec InstanceSpec) (*Instance, error) {
    // Use vSphere API to create VM
    vm, err := p.client.CreateVM(ctx, vmSpec)

    // Tag with ownership
    p.SetOwnershipTags(ctx, vm.UUID(), spec.Tags)

    // Attach ISO
    p.AttachBootMedia(ctx, vm.UUID(), spec.BootMedia)

    // Power on
    vm.PowerOn(ctx)

    return &Instance{ID: vm.UUID(), ...}, nil
}

func (p *VMwareProvider) GetHardwareIdentifiers(ctx context.Context, instanceID string) (*HardwareIdentifiers, error) {
    vm := p.client.GetVM(ctx, instanceID)
    return &HardwareIdentifiers{
        UUID: vm.Config.Uuid,
        SerialNumber: convertUUIDToSerial(vm.Config.Uuid),
    }, nil
}
```

#### AWS EC2 (Example Implementation)

```go
// pkg/infrastructure/aws/provider.go

type AWSProvider struct {
    ec2Client *ec2.Client
    s3Client  *s3.Client
    config    AWSConfig
}

func (p *AWSProvider) CreateInstance(ctx context.Context, spec InstanceSpec) (*Instance, error) {
    // 1. Upload Agent ISO to S3 (if not already uploaded)
    isoURL, err := p.uploadISOToS3(ctx, spec.BootMedia)

    // 2. Create EC2 instance with user-data that downloads ISO
    runInput := &ec2.RunInstancesInput{
        ImageId:      aws.String("ami-xxx"),  // Base AMI
        InstanceType: types.InstanceType(p.mapCPUToInstanceType(spec.CPUs)),
        MinCount:     aws.Int32(1),
        MaxCount:     aws.Int32(1),
        UserData:     aws.String(p.generateUserData(isoURL)),
        TagSpecifications: []types.TagSpecification{{
            ResourceType: types.ResourceTypeInstance,
            Tags:         p.convertTags(spec.Tags),
        }},
    }

    result, err := p.ec2Client.RunInstances(ctx, runInput)
    instance := result.Instances[0]

    return &Instance{
        ID:    *instance.InstanceId,
        Name:  spec.Name,
        State: string(instance.State.Name),
    }, nil
}

func (p *AWSProvider) GetHardwareIdentifiers(ctx context.Context, instanceID string) (*HardwareIdentifiers, error) {
    instance, err := p.describeInstance(ctx, instanceID)

    return &HardwareIdentifiers{
        UUID:         *instance.InstanceId,  // EC2 instance ID
        SerialNumber: p.getDMISerial(ctx, instance),  // From instance metadata
        MACAddress:   *instance.NetworkInterfaces[0].MacAddress,
    }, nil
}

func (p *AWSProvider) generateUserData(isoURL string) string {
    // User-data script that downloads ISO and boots
    return base64.StdEncoding.EncodeToString([]byte(`#!/bin/bash
        curl -o /tmp/agent.iso ` + isoURL + `
        mount -o loop /tmp/agent.iso /mnt
        kexec -l /mnt/images/vmlinuz --initrd=/mnt/images/initrd.img --command-line="..."
        kexec -e
    `))
}
```

#### Bare Metal (Tinkerbell Example)

```go
// pkg/infrastructure/tinkerbell/provider.go

type TinkerbelProvider struct {
    client *tinkerbell.Client
    config TinkerbelConfig
}

func (p *TinkerbelProvider) CreateInstance(ctx context.Context, spec InstanceSpec) (*Instance, error) {
    // 1. Find available hardware from Tinkerbell inventory
    hardware, err := p.findAvailableHardware(ctx, spec)

    // 2. Create workflow to provision hardware
    workflow := &tinkv1.Workflow{
        HardwareRef: hardware.ID,
        TemplateRef: p.config.ProvisioningTemplate,
        Data: map[string]string{
            "iso_url":    spec.BootMedia,
            "hostname":   spec.Name,
            "owner_tags": encodeJSON(spec.Tags),
        },
    }

    err = p.client.CreateWorkflow(ctx, workflow)

    // 3. Tinkerbell boots hardware with Agent ISO via iPXE

    return &Instance{
        ID:    hardware.ID,
        Name:  spec.Name,
        State: "provisioning",
        HardwareID: HardwareIdentifiers{
            UUID:         hardware.UUID,
            SerialNumber: hardware.SerialNumber,
            MACAddress:   hardware.MACAddress,
        },
    }, nil
}
```

### Platform-Specific CRD

Each platform would have its own CRD that wraps the common pattern:

```yaml
# AWS Example
apiVersion: aws.hcp.open-cluster-management.io/v1alpha1
kind: AWSNodePoolTemplate
metadata:
  name: workers-aws
spec:
  nodePoolRef:
    name: my-cluster-workers

  # AWS-specific configuration
  region: us-east-1
  instanceType: m5.xlarge
  ami: ami-xxxxx
  subnet: subnet-xxxxx
  securityGroups:
    - sg-xxxxx

  # Common configuration
  agentISO:
    type: url
    url: https://assisted-service/agent.iso

  agentLabelSelector:
    nodepool: my-cluster-workers

  quota:
    maxVms: 50
    softMaxVms: 40
```

```yaml
# Bare Metal Example (Tinkerbell)
apiVersion: baremetal.hcp.open-cluster-management.io/v1alpha1
kind: BareMetalNodePoolTemplate
metadata:
  name: workers-baremetal
spec:
  nodePoolRef:
    name: my-cluster-workers

  # Bare metal-specific configuration
  hardwareSelector:
    matchLabels:
      location: datacenter-1
      rack: rack-a

  provisioningTemplate: agent-boot-template

  # Common configuration
  agentISO:
    type: url
    url: https://assisted-service/agent.iso

  agentLabelSelector:
    nodepool: my-cluster-workers

  quota:
    maxVms: 20  # In this case, max servers
    softMaxVms: 15
```

### Shared Controller Logic

The reconciliation logic would be largely shared:

```go
// pkg/controller/nodepool_template_controller.go

type NodePoolTemplateReconciler struct {
    client.Client
    Provider infrastructure.Provider  // Platform-specific implementation
}

func (r *NodePoolTemplateReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // This logic is platform-agnostic!

    template := r.getTemplate(ctx, req)

    // Get desired replicas from NodePool
    desiredReplicas := r.getDesiredReplicas(ctx, template)

    // List current instances using Provider interface
    instances, err := r.Provider.ListInstances(ctx, InstanceFilter{
        Tags: map[string]string{
            "owner": fmt.Sprintf("%s/%s", template.Namespace, template.Name),
        },
    })

    // Calculate diff
    diff := desiredReplicas - len(instances)

    // Scale up
    if diff > 0 {
        for i := 0; i < diff; i++ {
            spec := r.buildInstanceSpec(template, i)
            r.Provider.CreateInstance(ctx, spec)
        }
    }

    // Agent reconciliation (platform-agnostic)
    r.reconcileAgents(ctx, template, instances)

    return ctrl.Result{}, nil
}

func (r *NodePoolTemplateReconciler) reconcileAgents(ctx context.Context, template Template, instances []*Instance) error {
    // Get all Agents
    agents := r.listAgents(ctx, template.Namespace)

    // Match Agents to instances by hardware ID
    for _, agent := range agents {
        agentUUID := agent.Status.Inventory.SystemVendor.UUID

        for _, instance := range instances {
            if instance.HardwareID.UUID == agentUUID {
                // Apply labels, finalizers, annotations
                r.ensureAgentLabels(agent, template)
                r.ensureAgentFinalizer(agent, template, instance)
                r.ensureAgentAnnotations(agent, template, instance)
            }
        }
    }
}
```

---

## Flow Diagrams

### Swimlane Diagram 1: VM Creation and Agent Registration

```
Title: VM Creation and Agent Registration Flow

User | VMwareNodePoolTemplate Controller | vSphere | Agent ISO | Agent CR | NodePool Controller
-----|-----------------------------------|---------|-----------|----------|--------------------

Create NodePool\n(replicas: 3) ->|
                                   |
Create VMwareNodePoolTemplate ->   |
referencing NodePool               |
                                   |
                                   | Read NodePool\nreplicas: 3
                                   |
                                   | Calculate diff\n3 - 0 = 3 VMs to create
                                   |
                                   | Check MaxVMs\nlimit (50) ✓
                                   |
                                   | Upload/Prepare\nAgent ISO ->
                                   |                            | Store ISO in\ndatastore
                                   |<--------------------------  |
                                   |
                                   | Create VM 1\n(workers-n01) ->
                                   |                            | VM created\nUUID: 421234
                                   |                            |
                                   |                            | Tag ownership:\ndefault/workers
                                   |                            |
                                   |                            | Attach Agent ISO
                                   |                            |
                                   |                            | Power on VM
                                   |<--------------------------  |
                                   |
                                   | Create VM 2\n(workers-n02) ->
                                   |                            | [Same as VM 1]
                                   |<--------------------------  |
                                   |
                                   | Create VM 3\n(workers-n03) ->
                                   |                            | [Same as VM 1]
                                   |<--------------------------  |
                                   |
                                   | Update status:\ncurrentReplicas: 3
                                   |
                                   |                            |
                                   |                            | VM boots ->
                                   |                            |            | Agent ISO\nstarts
                                   |                            |            |
                                   |                            |            | Discover hardware:\nUUID: 421234
                                   |                            |            |
                                   |                            |            | Register Agent ->
                                   |                            |            |              | Agent CR\ncreated
                                   |                            |            |              |
                                   | Reconcile Agents\n(periodic)          |              |
                                   |                                        |              |
                                   | List Agents in NS                      |              |
                                   |<---------------------------------------------------------|
                                   |                                        |              |
                                   | Match Agent UUID (421234)\nto VM UUID (421234)        |
                                   |                                        |              |
                                   | Apply labels:\nnodepool: my-cluster-workers --------->|
                                   |                                        |              |
                                   | Add finalizer:\nvmware.hcp/cleanup ---------------->|
                                   |                                        |              |
                                   | Add annotations:\nVM UUID, template ref ------------->|
                                   |                                        |              |
                                   | Set approved: true\nhostname: workers-n01 ---------->|
                                   |                                        |              |
                                   |                                        |              | Agent ready\nfor binding
                                   |                                        |              |
                                   |                                        |              |
                                   |                                        |              | Find Agents with\nlabel: nodepool=my-cluster-workers
                                   |                                        |              |<--------------
                                   |                                        |              | Bind Agent\nto NodePool
                                   |                                        |              |<--------------
                                   |                                        |              |
                                   |                                        |              | Install OpenShift\non node
                                   |                                        |              |<--------------
                                   |
                                   | Node joins cluster ✓
```

### Swimlane Diagram 2: Scale Down and VM Cleanup

```
Title: Scale Down and VM Cleanup Flow (Agent Deletion)

User | NodePool Controller | Agent CR | VMwareNodePoolTemplate Controller | vSphere
-----|---------------------|----------|----------------------------------|--------

Update NodePool\nreplicas: 3 → 1 ->|
                                    |
                                    | Determine which 2 Agents\nto unbind
                                    |
                                    | Mark Agent 1\nUnbinding: true ->
                                    |                            | Agent has\nUnbinding condition
                                    |                            |
                                    | Drain node                 |
                                    |                            |
                                    | Delete Agent CR ->         |
                                    |                            | Kubernetes calls\nfinalizer handler
                                    |                            |
                                    |                            | Finalizer intercepts\ndeletion
                                    |                            |
                                    |                            | Read annotations:\n- VM UUID: 421234\n- Template: default/workers\n- Datacenter: DC1
                                    |                            |
                                    |                            | Connect to vSphere
                                    |                            |
                                    |                            | Find VM by UUID\n(421234) ->
                                    |                            |                                  | VM found:\nworkers-n01
                                    |                            |                                  |
                                    |                            | Power off VM ->                  |
                                    |                            |                                  | VM powered off
                                    |                            |<--------------------------------  |
                                    |                            |                                  |
                                    |                            | Delete VM ->                     |
                                    |                            |                                  | VM deleted
                                    |                            |<--------------------------------  |
                                    |                            |
                                    |                            | Remove finalizer\nfrom Agent
                                    |                            |
                                    |<--------------------------  | Agent deletion\ncompletes
                                    |
                                    | [Repeat for Agent 2]
                                    |
                                    |                            | Reconcile VMs\n(periodic)
                                    |                            |
                                    |                            | List VMs in vSphere
                                    |                            |
                                    |                            | Count: 1 VM\n(workers-n03)
                                    |                            |
                                    |                            | Read NodePool\nreplicas: 1
                                    |                            |
                                    |                            | Diff: 1 - 1 = 0\n✓ In sync
                                    |                            |
                                    |                            | Update status:\ncurrentReplicas: 1
```

---

## Implementation Checklist

### For VMware (This Repository)

- [x] Define VMwareNodePoolTemplate CRD
- [x] Implement vSphere Provider interface
- [x] Controller: VM reconciliation
- [x] Controller: Agent reconciliation
- [x] Controller: Resource utilization polling
- [x] Finalizers: Template cleanup
- [x] Finalizers: Agent cleanup (VM deletion)
- [x] Finalizers: Secret protection
- [x] Ownership tags: VM tagging in vSphere
- [x] Labels: Agent labeling
- [x] Annotations: Agent metadata
- [x] Resource limits: MaxVMs, SoftMaxVMs
- [x] Metrics: Prometheus exporters
- [x] Documentation: User guide
- [x] Documentation: Architecture guide

### For Other Platforms (Template)

- [ ] **1. Define Platform CRD**
  - [ ] Create CRD schema (e.g., `AWSNodePoolTemplate`)
  - [ ] Add platform-specific fields (instance type, region, etc.)
  - [ ] Add common fields (agentISO, agentLabelSelector, quota)
  - [ ] Generate CRD manifests

- [ ] **2. Implement Provider Interface**
  - [ ] `CreateInstance()` - Create compute instance
  - [ ] `DeleteInstance()` - Delete compute instance
  - [ ] `ListInstances()` - List instances with ownership filter
  - [ ] `PrepareBootMedia()` - Upload/prepare Agent ISO
  - [ ] `AttachBootMedia()` - Attach ISO to instance (or configure PXE/user-data)
  - [ ] `GetHardwareIdentifiers()` - Extract UUID/SerialNumber/MAC
  - [ ] `GetResourceUtilization()` - Query platform quotas/limits
  - [ ] `SetOwnershipTags()` - Tag instances with ownership metadata
  - [ ] `GetOwnershipTags()` - Read instance ownership tags

- [ ] **3. Controller Implementation**
  - [ ] Main reconciliation loop
  - [ ] NodePool replica monitoring
  - [ ] Instance creation (scale up)
  - [ ] Instance cleanup (via Agent finalizer)
  - [ ] Agent discovery and labeling
  - [ ] Agent finalizer for cleanup
  - [ ] Template finalizer for bulk cleanup
  - [ ] Resource utilization polling
  - [ ] Status updates

- [ ] **4. Ownership & Safety**
  - [ ] Tag instances with ownership metadata
  - [ ] Validate ownership before managing instances
  - [ ] Refuse to manage untagged resources
  - [ ] Annotate Agents with cleanup metadata
  - [ ] Protect credentials (Secret finalizers)

- [ ] **5. Resource Limits**
  - [ ] Implement MaxVMs enforcement
  - [ ] Implement SoftMaxVMs warnings
  - [ ] Calculate EstimatedCapacity from platform quotas
  - [ ] Set ResourcesAvailable conditions

- [ ] **6. Observability**
  - [ ] Status conditions (Ready, ResourcesAvailable, etc.)
  - [ ] Kubernetes Events
  - [ ] Prometheus metrics
  - [ ] Logging

- [ ] **7. Testing**
  - [ ] Unit tests for provider interface
  - [ ] Unit tests for reconciliation logic
  - [ ] Integration tests (e2e)
  - [ ] Failure scenarios (quota limits, API errors, orphaned resources)

- [ ] **8. Documentation**
  - [ ] Installation guide
  - [ ] Configuration examples
  - [ ] Troubleshooting guide
  - [ ] Architecture documentation

---

## Platform Comparison Matrix

| Feature | VMware vSphere | AWS EC2 | Azure | Bare Metal (Tinkerbell) |
|---------|----------------|---------|-------|-------------------------|
| **Instance Creation** | `CreateVM` API | `RunInstances` API | `CreateVirtualMachine` API | Tinkerbell Workflow |
| **Boot Media** | Attach ISO to CD-ROM | User-data script to download ISO | Custom data + kexec | iPXE boot from Tinkerbell |
| **Hardware ID** | VM UUID | Instance ID + DMI Serial | VM ID + Serial | Hardware UUID from inventory |
| **Ownership Tags** | ExtraConfig (guestinfo.*) | EC2 Tags | Azure Tags | Tinkerbell Hardware labels |
| **Resource Monitoring** | vSphere Cluster/ResourcePool stats | CloudWatch quotas | Azure Monitor quotas | Custom inventory tracking |
| **Cleanup** | `DeleteVM` API | `TerminateInstances` API | `DeleteVirtualMachine` API | Deprovision workflow |
| **ISO Storage** | vSphere Datastore | S3 Bucket | Azure Blob Storage | HTTP server (Tinkerbell) |

---

## Appendix: Key Code Locations

### VMware Implementation (Reference)

```
api/v1alpha1/
├── vmwarenodepooltemplate_types.go    # CRD definition
└── resourcelimits_test.go             # ResourceLimits validation tests

controllers/
├── vmwarenodepooltemplate_controller.go  # Main reconciliation loop
├── vm_reconcile.go                       # VM creation/deletion
├── agent.go                              # Agent labeling/management
├── nodepool.go                           # NodePool replica monitoring
└── iso.go                                # ISO upload/preparation

pkg/vsphere/
├── client.go                           # vSphere client wrapper
├── vm.go                               # VM CRUD operations
├── resources.go                        # Resource utilization queries
└── iso.go                              # ISO upload to datastore

docs/
├── architecture.md                     # This document
├── resource-limits.md                  # Resource limits guide
└── resource-utilization.md             # Capacity planning guide
```

### Template for New Platform

```
api/v1alpha1/
├── <platform>nodepooltemplate_types.go   # Platform CRD
└── resourcelimits_test.go                # Shared validation tests

controllers/
├── <platform>nodepooltemplate_controller.go  # Main reconcile loop (mostly shared)
├── vm_reconcile.go                           # Instance reconcile (platform-agnostic)
├── agent.go                                  # Agent reconcile (fully shared)
└── nodepool.go                               # NodePool monitor (fully shared)

pkg/infrastructure/
├── provider.go                         # Provider interface definition
└── <platform>/
    ├── provider.go                     # Platform implementation
    ├── instance.go                     # Instance CRUD
    ├── boot_media.go                   # ISO/boot configuration
    └── monitoring.go                   # Resource utilization

docs/
└── <platform>-guide.md                 # Platform-specific docs
```

---

## Conclusion

This repository demonstrates a **proven pattern** for automating infrastructure provisioning for HCP Agent-based installations. The pattern is:

1. **Platform-agnostic** - Core logic works for any infrastructure
2. **Kubernetes-native** - Uses CRDs, controllers, finalizers, labels
3. **Safe** - Ownership tracking prevents accidental resource deletion
4. **Observable** - Rich status, conditions, events, and metrics
5. **Declarative** - GitOps-friendly resource definitions

By studying the VMware implementation, you can build integrations for **any hosting platform** that supports creating compute instances and attaching boot media. The abstractions, patterns, and safety mechanisms demonstrated here provide a solid foundation for production-grade infrastructure automation.
