# Infrastructure Automation Pattern for HCP Agent Deployments

**Version:** 2.0
**Date:** 2025-11-28
**Status:** Complete Reference Implementation

## Executive Summaries

### VMware Integration with HCP Agent Deployments

The VMware HCP Agent Companion provides seamless integration between Red Hat's Hosted Control Planes (HCP) and VMware vSphere infrastructure. It automatically provisions bare-metal-style virtual machines in vSphere, attaches Agent ISOs for bootstrapping, and orchestrates the complete lifecycle from VM creation through Kubernetes node registration. By monitoring NodePool replica counts and intelligently matching Agents to VMs via hardware identifiers (UUID/SerialNumber), the system maintains desired cluster capacity while enforcing resource limits and providing real-time capacity planning insights through periodic vSphere resource polling. This eliminates manual VM provisioning, enables GitOps-driven infrastructure management, and provides a declarative, Kubernetes-native approach to managing vSphere-backed HCP worker nodes with automatic cleanup, ownership tracking for safe multi-tenant operations, and comprehensive observability through conditions, events, and metrics.

### Using This Repository as a Platform Integration Pattern

This repository serves as a reference architecture for building infrastructure automation controllers that integrate any hosting platform with Red Hat's HCP Agent-based installation workflow. The pattern abstracts infrastructure provisioning into a pluggable controller implementing a common interface: create infrastructure instances (VMs, bare metal servers, cloud instances), attach Agent ISOs, track hardware identifiers for agent-to-infrastructure matching, and manage lifecycle through Kubernetes-native finalizers and labels. By studying the VMwareNodePoolTemplate controller's reconciliation loop, finalizer strategy, label management, and ownership tracking patterns, infrastructure teams can replicate this approach for AWS, Azure, GCP, OpenStack, bare metal provisioning systems (Tinkerbell, Ironic), or any platform capable of creating compute instances with ISO mounting or network boot capabilities. The key abstractions—resource monitoring with capacity estimation, declarative scaling driven by NodePool replicas, safety through ownership validation, and cleanup via cascading finalizers—are platform-agnostic and can be adapted by replacing vSphere API calls with provider-specific SDKs while maintaining the same Kubernetes CRD structure, reconciliation patterns, and operational semantics demonstrated in this reference implementation.

## Table of Contents

1. [Overview](#overview)
2. [CRD Relationships Deep Dive](#crd-relationships-deep-dive)
3. [Finalizer Strategy and Implementation](#finalizer-strategy-and-implementation)
4. [Label and Annotation Management](#label-and-annotation-management)
5. [Controller Reconciliation Loop](#controller-reconciliation-loop)
6. [Swimlane Diagrams](#swimlane-diagrams)
7. [Platform Abstraction Guide](#platform-abstraction-guide)

---

## Overview

### The Infrastructure Automation Challenge

Red Hat's Hosted Control Planes (HCP) uses an Agent-based installation model where worker nodes boot from Agent ISOs, discover hardware, and register as Agent resources in Kubernetes. The infrastructure that runs these Agents must:

1. **Exist before discovery**: Infrastructure must be provisioned before Agents can register
2. **Boot the Agent ISO**: Virtual CD-ROM, network boot (PXE/iPXE), or cloud-init mechanisms
3. **Report hardware identifiers**: UUID, SerialNumber, and MAC addresses for matching
4. **Scale dynamically**: Align with NodePool replica counts
5. **Clean up safely**: Delete only owned resources when scaled down or deleted

This repository provides a **production-ready reference implementation** for VMware vSphere that demonstrates the complete pattern.

### Design Principles

1. **Declarative Infrastructure-as-Code**: All resources defined as Kubernetes manifests
2. **GitOps-Ready**: Version-controlled, auditable infrastructure changes
3. **Safety-First**: Ownership validation prevents managing unrelated resources
4. **Observable**: Rich status, conditions, events, and Prometheus metrics
5. **Platform-Portable**: Patterns apply to any infrastructure provider

---

## CRD Relationships Deep Dive

### Primary Resources

```yaml
# External CRD: NodePool (hypershift.openshift.io/v1beta1)
# Defines desired worker capacity
apiVersion: hypershift.openshift.io/v1beta1
kind: NodePool
metadata:
  name: my-cluster-workers
  namespace: clusters
spec:
  replicas: 5  # ← Template reads this
  clusterName: my-cluster
  platform:
    type: Agent
    agent:
      agentLabelSelector:
        matchLabels:
          nodepool: my-cluster-workers  # ← Selects Agents

---
# External CRD: Agent (agent-install.openshift.io/v1beta1)
# Represents discovered hardware
apiVersion: agent-install.openshift.io/v1beta1
kind: Agent
metadata:
  name: agent-421234-abcd
  namespace: clusters-my-cluster  # ← Often different namespace
  labels:
    nodepool: my-cluster-workers  # ← Applied by Template
    vmware.hcp.open-cluster-management.io/managed-by: workers-vmware
    vmware.hcp.open-cluster-management.io/nodepool: my-cluster-workers
    vmware.hcp.open-cluster-management.io/binding: my-cluster-workers  # ← Tracks binding history
  finalizers:
    - vmware.hcp.open-cluster-management.io/agent-vm-cleanup  # ← Ensures VM cleanup
  annotations:
    vmware.hcp.open-cluster-management.io/vm-name: workers-vmware-n01
    vmware.hcp.open-cluster-management.io/vm-uuid: "421234..."
    vmware.hcp.open-cluster-management.io/datacenter: DC1
    vmware.hcp.open-cluster-management.io/credential-secret: vsphere-credentials
    vmware.hcp.open-cluster-management.io/credential-namespace: clusters
spec:
  approved: true  # ← Set by Template
  hostname: workers-vmware-n01  # ← Set to VM name
status:
  inventory:
    systemVendor:
      uuid: "421234..."  # ← Matches VM UUID
      serialNumber: "VMware-42 12 34 ..."  # ← Secondary match

---
# This Repository's CRD: VMwareNodePoolTemplate
apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1
kind: VMwareNodePoolTemplate
metadata:
  name: workers-vmware
  namespace: clusters
  finalizers:
    - vmware.hcp.open-cluster-management.io/finalizer  # ← Cleanup all infrastructure
spec:
  # References NodePool to get replica count
  nodePoolRef:
    name: my-cluster-workers

  # vSphere credentials
  vSphereCredentials:
    name: vsphere-credentials  # ← Secret with finalizer protection

  # VM specifications
  vmTemplate:
    datacenter: DC1
    cluster: Cluster1
    datastore: datastore1
    network: VM Network
    numCPUs: 8
    memoryMB: 16384
    diskSizeGB: 120
    namePrefix: workers-vmware  # ← Generates: workers-vmware-n01, n02, ...

    # Advanced config
    advancedConfig:
      diskEnableUUID: true  # ← Required for Kubernetes
      nestedVirtualization: true

  # VM quota limits
  quota:
    maxVms: 50  # ← Hard limit (blocks creation)
    softMaxVms: 40  # ← Warning threshold

  # Agent ISO configuration
  agentISO:
    type: datastore  # or "url"
    datastorePath: "[datastore1] iso/agent.iso"

  # Labels applied to discovered Agents
  agentLabelSelector:
    nodepool: my-cluster-workers  # ← REQUIRED for NodePool matching
    environment: production
    region: us-east

status:
  # Replica tracking
  desiredReplicas: 5  # ← From NodePool
  currentReplicas: 5  # ← Actual VMs
  readyReplicas: 5    # ← Powered on VMs

  # Per-VM status
  vmStatus:
    - name: workers-vmware-n01
      uuid: "421234..."
      serialNumber: "VMware-42 12 34 ..."
      powerState: poweredOn
      agentName: agent-421234-abcd  # ← Linked Agent
      phase: Running
      lastTransitionTime: "2025-11-28T10:00:00Z"

  # Resource utilization (polled periodically)
  resourceUtilization:
    datastore:
      name: datastore1
      capacityGB: 1000
      freeSpaceGB: 500
      usedGB: 500
      percentUsed: 50
    compute:
      resourceType: Cluster
      name: Cluster1
      cpuTotalMhz: 100000
      cpuAvailableMhz: 50000
      cpuPercentUsed: 50
      memoryTotalMb: 512000
      memoryAvailableMb: 256000
      memoryPercentUsed: 50
    estimatedVMCapacity: 42  # ← Min(storage, CPU, memory capacity)
    softLimitExceeded: false
    lastUpdated: "2025-11-28T10:05:00Z"

  # Conditions
  conditions:
    - type: Ready
      status: "True"
      reason: AllReady
      message: "All 5 VMs are ready"
    - type: VSphereConnected
      status: "True"
      reason: Connected
      message: "Successfully connected to vSphere"
    - type: NodePoolFound
      status: "True"
      reason: NodePoolFound
      message: "NodePool found with 5 replicas"
    - type: ResourcesValidated
      status: "True"
      reason: ResourcesValidated
      message: "All vSphere resources exist and are accessible"
    - type: ResourcesAvailable
      status: "True"
      reason: SufficientResources
      message: "Can create 42 VMs (need 0)"
```

### Relationship Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Intent                              │
│                                                                   │
│  NodePool.spec.replicas: 5                                       │
│    ↓                                                              │
│    └─ Defines desired worker node count                          │
└────────────────┬──────────────────────────────────────────────────┘
                 │
                 │ (1) Read by
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              Infrastructure Provisioning                         │
│                                                                   │
│  VMwareNodePoolTemplate                                          │
│    ├─ Reads NodePool.spec.replicas → desiredReplicas = 5        │
│    ├─ Counts existing VMs → currentReplicas = 3                 │
│    ├─ Calculates diff → 5 - 3 = 2 VMs to create                 │
│    ├─ Checks MaxVMs limit (50) ✓                                │
│    └─ Creates 2 new VMs                                          │
└────────────────┬──────────────────────────────────────────────────┘
                 │
                 │ (2) Creates & Tags
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                   vSphere Infrastructure                         │
│                                                                   │
│  VM: workers-vmware-n04                                          │
│    ├─ UUID: 421236...                                            │
│    ├─ SerialNumber: VMware-42 12 36 ...                         │
│    ├─ ExtraConfig:                                               │
│    │   └─ guestinfo.vmware-hcp.template: "clusters/workers-vmware"│
│    ├─ CD-ROM: Agent ISO attached                                 │
│    └─ PowerState: poweredOn                                      │
└────────────────┬──────────────────────────────────────────────────┘
                 │
                 │ (3) Boots & Registers
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Discovered Agent Resource                       │
│                                                                   │
│  Agent: agent-421236-efgh                                        │
│    ├─ status.inventory.systemVendor.uuid: "421236..."           │
│    │   ↑                                                          │
│    │   └─ Matches VM UUID (discovery mechanism)                  │
│    │                                                              │
│    ├─ Labels: (applied by Template reconciler)                  │
│    │   ├─ nodepool: my-cluster-workers                          │
│    │   ├─ vmware.hcp/managed-by: workers-vmware                 │
│    │   ├─ vmware.hcp/nodepool: my-cluster-workers               │
│    │   └─ vmware.hcp/binding: my-cluster-workers                │
│    │                                                              │
│    ├─ Finalizer: vmware.hcp/agent-vm-cleanup                    │
│    │   └─ Ensures VM deletion when Agent is deleted             │
│    │                                                              │
│    └─ Annotations: (metadata for cleanup)                       │
│        ├─ vmware.hcp/vm-uuid: "421236..."                       │
│        ├─ vmware.hcp/vm-name: "workers-vmware-n04"              │
│        ├─ vmware.hcp/datacenter: "DC1"                          │
│        ├─ vmware.hcp/credential-secret: "vsphere-credentials"   │
│        └─ vmware.hcp/credential-namespace: "clusters"           │
└────────────────┬──────────────────────────────────────────────────┘
                 │
                 │ (4) Selected by
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    NodePool Binding                              │
│                                                                   │
│  NodePool finds Agents with:                                    │
│    labels.nodepool == "my-cluster-workers"                      │
│      ↓                                                            │
│      └─ Binds Agent to NodePool                                  │
│      └─ Triggers OS installation                                 │
│      └─ Node joins cluster                                       │
└─────────────────────────────────────────────────────────────────┘
```

### Cross-Namespace Relationships

**Important**: The Template, NodePool, and Secret are in the **same namespace** (e.g., `clusters`), but Agents are often in a **different namespace** (e.g., `clusters-my-cluster`).

The Template discovers the Agent namespace from the HostedCluster resource:

```go
// controllers/agent.go:109
func (r *VMwareNodePoolTemplateReconciler) getAgentNamespace(ctx context.Context, template *Template) (string, error) {
    // 1. Find HostedCluster in template's namespace
    hc := FindHostedClusterInNamespace(template.Namespace)

    // 2. Read agentNamespace from spec
    agentNS := hc.Spec.Platform.Agent.AgentNamespace

    // 3. Fall back to template namespace if not found
    if agentNS == "" {
        agentNS = template.Namespace
    }

    return agentNS, nil
}
```

**References in code**: `controllers/agent.go:109-149`

---

## Finalizer Strategy and Implementation

### Overview of Finalizers

Finalizers are Kubernetes mechanisms that prevent resource deletion until cleanup tasks complete. This repository uses **three distinct finalizers** for safe, cascading cleanup.

### 1. Template Finalizer

**Name**: `vmware.hcp.open-cluster-management.io/finalizer`
**Location**: `VMwareNodePoolTemplate.metadata.finalizers`
**Purpose**: Ensure all infrastructure is cleaned up when template is deleted

#### Implementation

```go
// controllers/vmwarenodepooltemplate_controller.go:46
const finalizerName = "vmware.hcp.open-cluster-management.io/finalizer"

// Added during normal reconciliation
func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    template := &vmwarev1alpha1.VMwareNodePoolTemplate{}

    // Handle deletion
    if !template.DeletionTimestamp.IsZero() {
        return r.reconcileDelete(ctx, template, log)
    }

    // Add finalizer if not present
    if !controllerutil.ContainsFinalizer(template, finalizerName) {
        controllerutil.AddFinalizer(template, finalizerName)
        return ctrl.Result{}, r.Update(ctx, template)
    }

    // ... normal reconciliation
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:124-134`

#### Cleanup Actions

```go
// controllers/vmwarenodepooltemplate_controller.go:337
func (r *Reconciler) reconcileDelete(ctx context.Context, template *Template) (ctrl.Result, error) {
    log.Info("Deleting VMwareNodePoolTemplate - scaling down to 0")

    // 1. Set desired replicas to 0
    template.Status.DesiredReplicas = 0

    // 2. Connect to vSphere
    vClient, err := vsphere.NewClient(ctx, creds)

    // 3. Use normal VM reconciliation to delete all VMs
    //    This leverages the same logic as scale-down
    if err := r.reconcileVMs(ctx, vClient, template, log); err != nil {
        return ctrl.Result{RequeueAfter: requeueAfterError}, nil
    }

    // 4. Wait for all VMs to be deleted
    if template.Status.CurrentReplicas > 0 {
        log.Info("Waiting for VMs to be deleted", "remaining", template.Status.CurrentReplicas)
        return ctrl.Result{RequeueAfter: requeueAfterError}, nil
    }

    // 5. Remove finalizer from Secret
    if err := r.removeSecretFinalizer(ctx, credNamespace, credName, log); err != nil {
        log.Error(err, "Failed to remove finalizer from secret, but continuing")
    }

    // 6. Remove finalizer from Template (allows deletion to proceed)
    controllerutil.RemoveFinalizer(template, finalizerName)
    return ctrl.Result{}, r.Update(ctx, template)
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:337-430`

**Key Design**: Instead of implementing separate deletion logic, the finalizer sets `desiredReplicas = 0` and reuses the existing `reconcileVMs()` function. This ensures deletion logic matches creation logic.

### 2. Agent Finalizer

**Name**: `vmware.hcp.open-cluster-management.io/agent-vm-cleanup`
**Location**: `Agent.metadata.finalizers`
**Purpose**: Delete the corresponding VM when an Agent is deleted (e.g., during scale-down)

#### Implementation

```go
// controllers/agent.go:36
const agentFinalizerName = "vmware.hcp.open-cluster-management.io/agent-vm-cleanup"

// Added when Agent matches a VM
func (r *Reconciler) reconcileAgents(ctx context.Context, template *Template) error {
    agents := ListAgents(ctx, agentNamespace)

    for _, agent := range agents {
        // Match Agent to VM by UUID/SerialNumber
        if !MatchesVM(agent, template.Status.VMStatus) {
            continue
        }

        // Add finalizer if not present
        if !controllerutil.ContainsFinalizer(agent, agentFinalizerName) {
            controllerutil.AddFinalizer(agent, agentFinalizerName)
            needsUpdate = true
        }

        // Add annotations for cleanup metadata
        annotations[vmware.hcp/vm-uuid] = vmUUID
        annotations[vmware.hcp/vm-name] = vmName
        annotations[vmware.hcp/datacenter] = datacenter
        annotations[vmware.hcp/credential-secret] = credName
        annotations[vmware.hcp/credential-namespace] = credNS

        if needsUpdate {
            r.Update(ctx, agent)
        }
    }
}
```

**Reference**: `controllers/agent.go:248-252` and `controllers/agent.go:456-471`

#### Cleanup Actions

```go
// controllers/vmwarenodepooltemplate_controller.go:432
func (r *Reconciler) reconcileAgentFinalizer(ctx context.Context, agent *Agent) (ctrl.Result, error) {
    // 1. Check if Agent has our finalizer and is being deleted
    if !agent.DeletionTimestamp.IsZero() && HasFinalizer(agent, agentFinalizerName) {

        // 2. Read cleanup metadata from annotations
        vmUUID := agent.Annotations[vmware.hcp/vm-uuid]
        vmName := agent.Annotations[vmware.hcp/vm-name]
        datacenter := agent.Annotations[vmware.hcp/datacenter]
        credName := agent.Annotations[vmware.hcp/credential-secret]
        credNS := agent.Annotations[vmware.hcp/credential-namespace]

        // 3. Load template (if still exists)
        template := &VMwareNodePoolTemplate{}
        templateNotFound := false
        if err := r.Get(ctx, templateName, template); err != nil {
            if errors.IsNotFound(err) {
                templateNotFound = true
                // Continue - use annotations for cleanup
            }
        }

        // 4. Connect to vSphere
        creds := vsphere.LoadCredentialsFromSecret(ctx, r.Client, credNS, credName)
        vClient := vsphere.NewClient(ctx, creds)
        vClient.SetDatacenter(ctx, datacenter)

        // 5. Find VM by UUID
        vm := vClient.FindVMByName(ctx, vmName)

        // 6. Validate ownership (if template still exists)
        if !templateNotFound {
            expectedOwner := fmt.Sprintf("%s/%s", template.Namespace, template.Name)
            if err := vClient.ValidateVMOwnership(ctx, vm, expectedOwner); err != nil {
                log.Error(err, "VM ownership validation failed - refusing to delete")
                // Remove finalizer anyway to prevent blocking
                controllerutil.RemoveFinalizer(agent, agentFinalizerName)
                return ctrl.Result{}, r.Update(ctx, agent)
            }
        }

        // 7. Delete VM
        if err := vClient.DestroyVM(ctx, vm); err != nil {
            log.Error(err, "Failed to destroy VM")
        }

        // 8. Update template status (if template still exists)
        if !templateNotFound {
            // Remove VM from template.status.vmStatus
            newVMStatus := RemoveVMFromStatus(template.Status.VMStatus, agent.Name)
            template.Status.VMStatus = newVMStatus
            template.Status.CurrentReplicas = int32(len(newVMStatus))
            r.Status().Update(ctx, template)
        }

        // 9. Remove finalizer (allows Agent deletion to proceed)
        controllerutil.RemoveFinalizer(agent, agentFinalizerName)
        return ctrl.Result{}, r.Update(ctx, agent)
    }
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:432-636`

**Key Design**: The finalizer stores all necessary metadata in Agent annotations, allowing VM cleanup even if the Template has been deleted. This handles the race condition where a Template is deleted while Agents are still unbinding.

#### Watch Configuration

The controller watches Agent resources to trigger finalizer reconciliation:

```go
// controllers/vmwarenodepooltemplate_controller.go:688
func (r *Reconciler) SetupWithManager(mgr ctrl.Manager) error {
    builder := ctrl.NewControllerManagedBy(mgr).
        For(&vmwarev1alpha1.VMwareNodePoolTemplate{})

    // Watch Agents - triggers two types of reconciliation:
    // 1. Reconcile the Agent itself (for finalizer handling)
    // 2. Reconcile the Template (for status updates)
    agentGVK := schema.GroupVersionKind{
        Group:   "agent-install.openshift.io",
        Version: "v1beta1",
        Kind:    "Agent",
    }

    builder = builder.
        Watches(&agentGVK, &handler.EnqueueRequestForObject{}).  // (1)
        Watches(&agentGVK, handler.EnqueueRequestsFromMapFunc(r.mapAgentToTemplates))  // (2)

    return builder.Complete(r)
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:688-729`

### 3. Secret Finalizer

**Name**: `vmware.hcp.open-cluster-management.io/secret-in-use`
**Location**: `Secret.metadata.finalizers` (vSphere credentials Secret)
**Purpose**: Prevent credential deletion while VMs exist

#### Implementation

```go
// controllers/vmwarenodepooltemplate_controller.go:47
const secretFinalizerName = "vmware.hcp.open-cluster-management.io/secret-in-use"

// Added when first VM is created
func (r *Reconciler) reconcileVMs(ctx context.Context, vClient *vsphere.Client, template *Template) error {
    if diff > 0 {  // Scaling up
        // If this is the first VM, add finalizer to the secret
        if currentReplicas == 0 {
            credNamespace := template.Namespace
            credName := defaultCredentialSecretName
            if template.Spec.VSphereCredentials != nil {
                credName = template.Spec.VSphereCredentials.Name
            }

            if err := r.ensureSecretFinalizer(ctx, credNamespace, credName, log); err != nil {
                log.Error(err, "Failed to add finalizer to secret, but continuing")
            }
        }

        // Create VMs...
    }
}
```

**Reference**: `controllers/vm_reconcile.go:88-99`

#### Cleanup Actions

```go
// controllers/vmwarenodepooltemplate_controller.go:754
func (r *Reconciler) removeSecretFinalizer(ctx context.Context, credNS, credName string) error {
    secret := &corev1.Secret{}
    if err := r.Get(ctx, client.ObjectKey{Namespace: credNS, Name: credName}, secret); err != nil {
        if errors.IsNotFound(err) {
            return nil  // Secret already deleted
        }
        return err
    }

    // Only remove if finalizer exists
    if controllerutil.RemoveFinalizer(secret, secretFinalizerName) {
        if err := r.Update(ctx, secret); err != nil {
            return err
        }
        log.Info("Removed finalizer from vSphere credentials secret")
    }

    return nil
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:754-780`

**Key Design**: The finalizer is added when the first VM is created and removed when the template is deleted (after all VMs are cleaned up). This prevents accidental credential deletion that would break running infrastructure.

### Ownership Validation

All deletion operations validate ownership before proceeding:

```go
// controllers/vm_reconcile.go:223
func (r *Reconciler) getCurrentVMs(ctx context.Context, vClient *vsphere.Client, template *Template) ([]VMInfo, error) {
    vms := vClient.ListVMsInFolder(ctx, folder)

    for _, vm := range vms {
        // Check if VM name starts with our prefix
        if !strings.HasPrefix(vm.Name, prefix) {
            continue
        }

        // CRITICAL: Check template ownership tag
        templateOwner := vsphere.GetVMTag(vm, "template")
        expectedOwner := fmt.Sprintf("%s/%s", template.Namespace, template.Name)

        // SAFETY: Reject VMs without ownership tags
        if templateOwner == "" {
            log.Info("OWNERSHIP MISMATCH: VM has no template ownership tag - refusing to manage",
                "vm", vm.Name,
                "expectedTag", "guestinfo.vmware-hcp.template",
                "expectedValue", expectedOwner)
            continue
        }

        // SAFETY: Reject VMs belonging to different templates
        if templateOwner != expectedOwner {
            log.Info("OWNERSHIP MISMATCH: VM belongs to different template",
                "vm", vm.Name,
                "expectedOwner", expectedOwner,
                "actualOwner", templateOwner)
            continue
        }

        // Ownership validated - safe to manage
        result = append(result, VMInfo{VM: vm, ...})
    }

    return result, nil
}
```

**Reference**: `controllers/vm_reconcile.go:199-292`

---

## Label and Annotation Management

### Label Hierarchy

The controller manages multiple categories of labels on Agent resources:

#### 1. Management Labels (Auto-Applied)

```yaml
labels:
  vmware.hcp.open-cluster-management.io/managed-by: "workers-vmware"
  vmware.hcp.open-cluster-management.io/nodepool: "my-cluster-workers"
  vmware.hcp.open-cluster-management.io/binding: "my-cluster-workers"
```

**Purpose**:
- `managed-by`: Identifies which template manages this Agent
- `nodepool`: Associates Agent with NodePool (for selection)
- `binding`: Tracks binding history (critical for scale-down detection)

**Reference**: `controllers/agent.go:254-264` and `controllers/agent.go:366-401`

#### 2. User-Defined Labels (From Spec)

```yaml
# From VMwareNodePoolTemplate.spec.agentLabelSelector
labels:
  nodepool: "my-cluster-workers"  # REQUIRED for NodePool matching
  environment: "production"
  region: "us-east"
  team: "platform"
```

**Reference**: `controllers/agent.go:356-361`

### The Binding Label Pattern

The `binding` label implements a **critical safety mechanism** for distinguishing between:
1. **New Agents** that are unbound (never bound, no binding label) → Keep
2. **Managed Agents** that are unbinding (were bound, have binding label) → Delete

```go
// controllers/agent.go:375
// Handle binding label - this label tracks if an agent was ever bound
bindingLabel := "vmware.hcp.open-cluster-management.io/binding"
existingBindingLabel := labels[bindingLabel]

if existingBindingLabel == "" {
    // No binding label yet - only add when agent becomes bound
    if isAgentBound(agent) {
        labels[bindingLabel] = nodePoolName
        needsUpdate = true
    }
} else {
    // Binding label exists - NEVER remove it (even when unbinding)
    // This persistence allows us to detect which unbound agents should be deleted
}

// Later, during unbinding detection:
if isAgentUnbindingOrUnbound(agent) {
    hasFinalizer := controllerutil.ContainsFinalizer(agent, agentFinalizerName)
    managedBy := labels["vmware.hcp/managed-by"]
    bindingLabel := labels["vmware.hcp/binding"]

    // Only delete if agent has our markers AND was previously bound
    if hasFinalizer && managedBy != "" && bindingLabel != "" {
        log.Info("Agent is unbinding and was managed - deleting to trigger VM cleanup")
        r.Delete(ctx, agent)  // Triggers finalizer → VM deletion
    } else {
        // Agent is unbound but never bound - this is a NEW agent, keep it
        log.Info("Agent is unbound but no binding label - treating as new agent")
    }
}
```

**Reference**: `controllers/agent.go:278-342`

### Annotation Usage

Annotations store metadata required for cleanup operations:

```yaml
annotations:
  # VM identification
  vmware.hcp.open-cluster-management.io/vm-name: "workers-vmware-n01"
  vmware.hcp.open-cluster-management.io/vm-uuid: "421234-abcd-5678-efgh"

  # vSphere location
  vmware.hcp.open-cluster-management.io/datacenter: "DC1"
  vmware.hcp.open-cluster-management.io/folder: "HCP-Workers"

  # Credentials for cleanup
  vmware.hcp.open-cluster-management.io/credential-secret: "vsphere-credentials"
  vmware.hcp.open-cluster-management.io/credential-namespace: "clusters"

  # Template reference
  vmware.hcp.open-cluster-management.io/template: "clusters/workers-vmware"
```

**Why Annotations?**: These are operational metadata, not used for selection. Storing them as annotations:
1. Allows Agent finalizer to delete VMs even if Template is deleted
2. Provides audit trail
3. Doesn't pollute label space

**Reference**: `controllers/agent.go:450-471`

### VM Ownership Tags (vSphere ExtraConfig)

VMs are tagged in vSphere with ownership information:

```go
// controllers/vm_reconcile.go:322
func (r *Reconciler) createVM(ctx context.Context, vClient *vsphere.Client, template *Template, vmName string) error {
    // Build ExtraConfig with ownership tag
    extraConfig := make(map[string]string)

    // Copy user-specified ExtraConfig
    for k, v := range template.Spec.VMTemplate.ExtraConfig {
        extraConfig[k] = v
    }

    // Add ownership tag (CRITICAL for safety)
    templateOwner := fmt.Sprintf("%s/%s", template.Namespace, template.Name)
    extraConfig["guestinfo.vmware-hcp.template"] = templateOwner

    // Create VM with ownership tag included from the start
    spec := vsphere.VMSpec{
        Name:        vmName,
        ExtraConfig: extraConfig,
        // ... other fields
    }

    vm, err := vClient.CreateVM(ctx, spec, resourcePool, folder)
    return err
}
```

**Reference**: `controllers/vm_reconcile.go:322-352`

**vSphere Storage Format**:
```
VM → Configuration → Advanced → Configuration Parameters → Edit Configuration
  guestinfo.vmware-hcp.template = "clusters/workers-vmware"
```

This appears in vCenter UI under: **VM Options → Advanced → Configuration Parameters**

---

## Controller Reconciliation Loop

### Main Reconciliation Entry Point

```go
// controllers/vmwarenodepooltemplate_controller.go:92
func (r *VMwareNodePoolTemplateReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // STEP 1: RESOURCE RESOLUTION
    // Try to fetch as VMwareNodePoolTemplate first
    template := &vmwarev1alpha1.VMwareNodePoolTemplate{}
    err := r.Get(ctx, req.NamespacedName, template)

    // If not found as template, try as Agent (for finalizer handling)
    if err != nil && errors.IsNotFound(err) {
        agent := &unstructured.Unstructured{}
        agent.SetGroupVersionKind(agentGVK)
        if agentErr := r.Get(ctx, req.NamespacedName, agent); agentErr == nil {
            // This is an Agent deletion - handle its finalizer
            return r.reconcileAgentFinalizer(ctx, agent, log)
        }
        return ctrl.Result{}, nil  // Resource not found
    }

    // STEP 2: DELETION HANDLING
    if !template.ObjectMeta.DeletionTimestamp.IsZero() {
        return r.reconcileDelete(ctx, template, log)
    }

    // STEP 3: FINALIZER MANAGEMENT
    if !controllerutil.ContainsFinalizer(template, finalizerName) {
        controllerutil.AddFinalizer(template, finalizerName)
        if err := r.Update(ctx, template); err != nil {
            return ctrl.Result{}, err
        }
    }

    // STEP 4: NORMAL RECONCILIATION
    return r.reconcileNormal(ctx, template, log)
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:92-138`

**Key Design**: The reconcile function handles **both** Template and Agent resources. When an Agent is deleted, the same controller reconciles it to handle the VM cleanup finalizer.

### Normal Reconciliation Flow

```go
// controllers/vmwarenodepooltemplate_controller.go:140
func (r *Reconciler) reconcileNormal(ctx context.Context, template *Template, log logr.Logger) (ctrl.Result, error) {
    // Update observed generation
    template.Status.ObservedGeneration = template.Generation

    // STEP 1: VSPHERE CONNECTION
    // Get credentials
    credNamespace := template.Namespace
    credName := defaultCredentialSecretName
    if template.Spec.VSphereCredentials != nil {
        credName = template.Spec.VSphereCredentials.Name
    }

    creds, err := vsphere.LoadCredentialsFromSecret(ctx, r.Client, credNamespace, credName)
    if err != nil {
        template.SetCondition(ConditionTypeVSphereConnected, metav1.ConditionFalse,
            "CredentialsNotFound", fmt.Sprintf("Failed to load credentials: %v", err))
        r.Status().Update(ctx, template)
        return ctrl.Result{RequeueAfter: requeueAfterError}, nil
    }

    // Create vSphere client
    vClient, err := vsphere.NewClient(ctx, creds)
    if err != nil {
        template.SetCondition(ConditionTypeVSphereConnected, metav1.ConditionFalse,
            "ConnectionFailed", fmt.Sprintf("Failed to connect: %v", err))
        r.Status().Update(ctx, template)
        return ctrl.Result{RequeueAfter: requeueAfterError}, nil
    }
    defer vClient.Close(ctx)

    // Set datacenter and validate
    vClient.SetDatacenter(ctx, template.Spec.VMTemplate.Datacenter)
    if err := vClient.Validate(ctx); err != nil {
        template.SetCondition(ConditionTypeVSphereConnected, metav1.ConditionFalse,
            "ValidationFailed", fmt.Sprintf("Connection validation failed: %v", err))
        r.Status().Update(ctx, template)
        return ctrl.Result{RequeueAfter: requeueAfterError}, nil
    }

    template.SetCondition(ConditionTypeVSphereConnected, metav1.ConditionTrue,
        "Connected", "Successfully connected to vSphere")

    // STEP 2: RESOURCE UTILIZATION POLLING
    // Poll vSphere for capacity (event-driven + periodic)
    if err := r.reconcileResourceUtilization(ctx, vClient, template, log); err != nil {
        log.Error(err, "Failed to poll resource utilization, continuing")
    }

    // STEP 3: DESIRED REPLICA CALCULATION
    desiredReplicas := int32(0)
    if template.Spec.TestMode {
        // Test mode: use replicas from spec
        if template.Spec.Replicas != nil {
            desiredReplicas = *template.Spec.Replicas
        }
        template.SetCondition(ConditionTypeNodePoolFound, metav1.ConditionTrue,
            "TestMode", "Running in test mode")
    } else {
        // Normal mode: get replicas from NodePool
        nodePool, err := r.getNodePool(ctx, template, log)
        if err != nil {
            if errors.IsNotFound(err) {
                log.Info("NodePool deleted - scaling down to 0")
                desiredReplicas = 0
                template.SetCondition(ConditionTypeNodePoolFound, metav1.ConditionFalse,
                    "NodePoolDeleted", "NodePool was deleted - cleaning up")
            } else {
                template.SetCondition(ConditionTypeNodePoolFound, metav1.ConditionFalse,
                    "NodePoolNotFound", fmt.Sprintf("Failed to get NodePool: %v", err))
                r.Status().Update(ctx, template)
                return ctrl.Result{RequeueAfter: requeueAfterError}, nil
            }
        } else {
            // Ensure NodePool has correct matchLabels configured
            r.ensureNodePoolMatchLabels(ctx, nodePool, template, log)

            // Get replicas
            replicas, _, _ := unstructured.NestedInt64(nodePool.Object, "spec", "replicas")
            desiredReplicas = int32(replicas)
            template.SetCondition(ConditionTypeNodePoolFound, metav1.ConditionTrue,
                "NodePoolFound", fmt.Sprintf("NodePool found with %d replicas", replicas))
        }
    }

    template.Status.DesiredReplicas = desiredReplicas

    // STEP 4: VM RECONCILIATION
    if err := r.reconcileVMs(ctx, vClient, template, log); err != nil {
        log.Error(err, "Failed to reconcile VMs")
        template.SetCondition(ConditionTypeVMsCreated, metav1.ConditionFalse,
            "ReconciliationFailed", fmt.Sprintf("Failed to reconcile VMs: %v", err))
        r.Status().Update(ctx, template)
        return ctrl.Result{RequeueAfter: requeueAfterError}, nil
    }

    // STEP 5: AGENT RECONCILIATION
    if err := r.reconcileAgents(ctx, template, log); err != nil {
        log.Error(err, "Failed to reconcile Agents")
        // Don't fail reconciliation - agents may not exist yet
    }

    // STEP 6: STATUS UPDATE
    // Update overall ready condition
    if template.Status.ReadyReplicas == template.Status.DesiredReplicas {
        template.SetCondition(ConditionTypeReady, metav1.ConditionTrue,
            "AllReady", fmt.Sprintf("All %d VMs are ready", template.Status.DesiredReplicas))
    } else {
        template.SetCondition(ConditionTypeReady, metav1.ConditionFalse,
            "NotAllReady", fmt.Sprintf("%d/%d VMs are ready",
                template.Status.ReadyReplicas, template.Status.DesiredReplicas))
    }

    if err := r.Status().Update(ctx, template); err != nil {
        return ctrl.Result{}, err
    }

    // STEP 7: METRICS RECORDING
    if r.Metrics != nil {
        r.Metrics.RecordVMCount(template.Name, template.Namespace, template.Status.CurrentReplicas)
        r.Metrics.RecordVMReady(template.Name, template.Namespace, template.Status.ReadyReplicas)
    }

    // STEP 8: REQUEUE
    return ctrl.Result{RequeueAfter: requeueAfterSuccess}, nil
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:140-335`

### VM Reconciliation Sub-Function

```go
// controllers/vm_reconcile.go:34
func (r *Reconciler) reconcileVMs(ctx context.Context, vClient *vsphere.Client, template *Template) error {
    desiredReplicas := template.Status.DesiredReplicas

    // STEP 1: GET CURRENT STATE
    currentVMs, err := r.getCurrentVMs(ctx, vClient, template, log)
    if err != nil {
        return fmt.Errorf("failed to get current VMs: %w", err)
    }

    currentReplicas := int32(len(currentVMs))
    template.Status.CurrentReplicas = currentReplicas

    // STEP 2: CALCULATE DIFF
    diff := desiredReplicas - currentReplicas

    // STEP 3: SCALE UP
    if diff > 0 {
        // Check MaxVMs hard limit
        if template.Spec.Quota != nil &&
           template.Spec.Quota.IsMaxVmsReached(currentReplicas) {
            template.SetCondition(ConditionTypeResourcesAvailable, metav1.ConditionFalse,
                "MaxVMsReached", fmt.Sprintf("Maximum VM limit reached (%d)", currentReplicas))
            return nil  // Don't fail, just skip creation
        }

        // Adjust diff if would exceed MaxVMs
        if template.Spec.Quota != nil {
            maxVms := *template.Spec.Quota.MaxVms
            if currentReplicas + diff > maxVms {
                diff = maxVms - currentReplicas
                log.Info("Adjusted VM creation to respect MaxVMs limit")
            }
        }

        // Add Secret finalizer (first VM only)
        if currentReplicas == 0 {
            r.ensureSecretFinalizer(ctx, credNamespace, credName, log)
        }

        // Prepare ISO
        isoPath, err := r.prepareISO(ctx, vClient, template, log)
        if err != nil {
            return fmt.Errorf("failed to prepare ISO: %w", err)
        }
        template.Status.ISOPath = isoPath

        // Create VMs
        for i := int32(0); i < diff; i++ {
            vmName := r.generateNextVMName(template, currentVMs)
            if err := r.createVM(ctx, vClient, template, vmName, log); err != nil {
                log.Error(err, "Failed to create VM", "vmName", vmName)
                // Continue creating other VMs
            } else {
                log.Info("Successfully created VM", "vmName", vmName)
                r.Metrics.RecordVMCreated(template.Name, template.Namespace)
                currentVMs = append(currentVMs, VMInfo{Name: vmName})
            }
        }

        // Refresh VM list
        currentVMs, _ = r.getCurrentVMs(ctx, vClient, template, log)

    } else if diff < 0 {
        // STEP 4: SCALE DOWN
        // VMs will be cleaned up when NodePool unbinds Agents
        // Agent deletion triggers finalizer → VM deletion
        log.Info("Waiting for NodePool to unbind Agents",
            "current", currentReplicas, "desired", desiredReplicas)
    }

    // STEP 5: UPDATE STATUS
    vmStatusList := make([]vmwarev1alpha1.VMStatus, 0, len(currentVMs))
    readyCount := int32(0)

    for _, vmInfo := range currentVMs {
        vmStatus := vmwarev1alpha1.VMStatus{
            Name:         vmInfo.Name,
            UUID:         vmInfo.UUID,
            SerialNumber: vmInfo.SerialNumber,
            PowerState:   vmInfo.PowerState,
            Phase:        vmInfo.Phase,
        }

        if vmInfo.PowerState == "poweredOn" {
            vmStatus.Phase = "Running"
            readyCount++
        }

        vmStatusList = append(vmStatusList, vmStatus)
    }

    template.Status.VMStatus = vmStatusList
    template.Status.CurrentReplicas = int32(len(currentVMs))
    template.Status.ReadyReplicas = readyCount

    template.SetCondition(ConditionTypeVMsCreated, metav1.ConditionTrue,
        "VMsReconciled", fmt.Sprintf("Successfully reconciled VMs: %d/%d ready",
            readyCount, desiredReplicas))

    return nil
}
```

**Reference**: `controllers/vm_reconcile.go:34-185`

### Agent Reconciliation Sub-Function

This is the **most complex** reconciliation function, handling labels, finalizers, and agent lifecycle in a single, optimized pass.

```go
// controllers/agent.go:157
func (r *Reconciler) reconcileAgents(ctx context.Context, template *Template) error {
    // STEP 1: GET AGENT NAMESPACE
    agentNamespace, err := r.getAgentNamespace(ctx, template, log)
    if err != nil {
        agentNamespace = template.Namespace
    }

    // STEP 2: LIST ALL AGENTS (single List call)
    agentList := &unstructured.UnstructuredList{}
    agentList.SetGroupVersionKind(agentListGVK)
    if err := r.List(ctx, agentList, client.InNamespace(agentNamespace)); err != nil {
        return fmt.Errorf("failed to list Agents: %w", err)
    }

    // STEP 3: BUILD VM LOOKUP MAPS (single pass)
    vmByUUID := make(map[string]string)
    vmBySerial := make(map[string]string)
    for _, vmStatus := range template.Status.VMStatus {
        if vmStatus.UUID != "" {
            vmByUUID[vmStatus.UUID] = vmStatus.Name
        }
        if vmStatus.SerialNumber != "" {
            vmBySerial[vmStatus.SerialNumber] = vmStatus.Name
        }
    }

    // STEP 4: PROCESS EACH AGENT (single iteration)
    for i := range agentList.Items {
        agent := &agentList.Items[i]

        // Extract Agent identifiers
        agentUUID, _, _ := unstructured.NestedString(agent.Object, "status", "inventory", "systemVendor", "uuid")
        agentSerial, _, _ := unstructured.NestedString(agent.Object, "status", "inventory", "systemVendor", "serialNumber")

        // Check if Agent matches a VM
        isMatch := (agentUUID != "" && vmByUUID[agentUUID] != "") ||
                   (agentSerial != "" && vmBySerial[agentSerial] != "")
        if !isMatch {
            continue  // Skip non-matching agents
        }

        // CRITICAL: Add finalizer FIRST (before checking unbinding)
        needsUpdate := false
        if !controllerutil.ContainsFinalizer(agent, agentFinalizerName) {
            controllerutil.AddFinalizer(agent, agentFinalizerName)
            needsUpdate = true
        }

        // Add management labels
        labels := agent.GetLabels()
        if labels == nil {
            labels = make(map[string]string)
        }
        if labels["vmware.hcp/managed-by"] != template.Name {
            labels["vmware.hcp/managed-by"] = template.Name
            needsUpdate = true
        }

        // Update now if needed (before unbinding check)
        if needsUpdate {
            agent.SetLabels(labels)
            if err := r.Update(ctx, agent); err != nil {
                log.Error(err, "Failed to add finalizer/labels")
                continue
            }
        }

        // CHECK UNBINDING STATUS
        if isAgentUnbindingOrUnbound(agent) {
            hasFinalizer := controllerutil.ContainsFinalizer(agent, agentFinalizerName)
            managedBy := labels["vmware.hcp/managed-by"]
            bindingLabel := labels["vmware.hcp/binding"]

            // Delete if agent was previously bound (has binding label)
            if hasFinalizer && managedBy == template.Name && bindingLabel != "" {
                log.Info("Agent is unbinding - deleting to trigger VM cleanup")
                if err := r.Delete(ctx, agent); err != nil {
                    log.Error(err, "Failed to delete unbinding Agent")
                }
                continue  // Skip further processing
            } else {
                // Agent is unbound but never bound - keep it
                log.Info("Agent unbound but no binding label - treating as new")
            }
        }

        // APPLY ALL UPDATES IN ONE PASS
        needsUpdate = false

        // 1. User-defined labels
        for key, value := range template.Spec.AgentLabelSelector {
            if labels[key] != value {
                labels[key] = value
                needsUpdate = true
            }
        }

        // 2. NodePool label
        if template.Spec.NodePoolRef != nil {
            nodePoolName := template.Spec.NodePoolRef.Name
            if labels["vmware.hcp/nodepool"] != nodePoolName {
                labels["vmware.hcp/nodepool"] = nodePoolName
                needsUpdate = true
            }

            // 3. Binding label (only when bound)
            bindingLabel := labels["vmware.hcp/binding"]
            if bindingLabel == "" && isAgentBound(agent) {
                labels["vmware.hcp/binding"] = nodePoolName
                needsUpdate = true
            }
        }

        agent.SetLabels(labels)

        // 4. Hostname
        vmName := vmByUUID[agentUUID]
        if vmName == "" {
            vmName = vmBySerial[agentSerial]
        }
        currentHostname, _, _ := unstructured.NestedString(agent.Object, "spec", "hostname")
        if currentHostname != vmName {
            unstructured.SetNestedField(agent.Object, vmName, "spec", "hostname")
            needsUpdate = true
        }

        // 5. Approval
        approved, _, _ := unstructured.NestedBool(agent.Object, "spec", "approved")
        if !approved {
            unstructured.SetNestedField(agent.Object, true, "spec", "approved")
            needsUpdate = true
        }

        // 6. Annotations (cleanup metadata)
        annotations := agent.GetAnnotations()
        if annotations == nil {
            annotations = make(map[string]string)
        }
        if annotations["vmware.hcp/vm-name"] != vmName {
            annotations["vmware.hcp/vm-name"] = vmName
            annotations["vmware.hcp/vm-uuid"] = agentUUID
            annotations["vmware.hcp/datacenter"] = template.Spec.VMTemplate.Datacenter
            annotations["vmware.hcp/credential-secret"] = credName
            annotations["vmware.hcp/credential-namespace"] = template.Namespace
            agent.SetAnnotations(annotations)
            needsUpdate = true
        }

        // SINGLE UPDATE CALL (all changes batched)
        if needsUpdate {
            if err := r.Update(ctx, agent); err != nil {
                log.Error(err, "Failed to update Agent")
                continue
            }
            log.Info("Successfully updated Agent", "agent", agent.GetName())

            // Update template status with Agent name
            for i := range template.Status.VMStatus {
                if template.Status.VMStatus[i].UUID == agentUUID {
                    template.Status.VMStatus[i].AgentName = agent.GetName()
                    break
                }
            }
        }
    }

    return nil
}
```

**Reference**: `controllers/agent.go:157-503`

**Performance Optimizations**:
1. Single `List()` call for all agents (not per-VM)
2. Single `Update()` call per agent (batches all changes)
3. In-memory map lookups for VM matching (O(1) instead of O(n))
4. Early continue for non-matching agents

### Resource Utilization Polling

```go
// controllers/vmwarenodepooltemplate_controller.go:806
func (r *Reconciler) reconcileResourceUtilization(ctx context.Context, vClient *vsphere.Client, template *Template) error {
    // Check if polling is needed (time-based + event-driven)
    if !r.shouldPollResources(template) {
        log.V(1).Info("Skipping resource polling - not yet time")
        return nil
    }

    log.Info("Polling vSphere for resource utilization")

    // Query vSphere
    utilization, validation, err := vClient.GetResourceUtilization(ctx,
        template.Spec.VMTemplate,
        template.Spec.UseEffectiveCapacity)
    if err != nil {
        template.SetCondition(ConditionTypeResourcesValidated, metav1.ConditionFalse,
            "QueryFailed", fmt.Sprintf("Failed to query resources: %v", err))
        return err
    }

    // Update timestamp
    utilization.LastUpdated = metav1.Now()

    // Check soft limit
    if template.Spec.Quota != nil {
        utilization.SoftLimitExceeded =
            template.Spec.Quota.IsSoftLimitExceeded(utilization.EstimatedVMCapacity)
    }

    // Update status
    template.Status.ResourceUtilization = utilization
    template.Status.ResourceValidation = validation

    // Set conditions
    allValid := validation.Datacenter.Exists && validation.Datastore.Exists && validation.Network.Exists
    if allValid {
        template.SetCondition(ConditionTypeResourcesValidated, metav1.ConditionTrue,
            "ResourcesValidated", "All vSphere resources exist")
    } else {
        template.SetCondition(ConditionTypeResourcesValidated, metav1.ConditionFalse,
            "ValidationFailed", "Some resources are invalid")
    }

    // Check capacity
    needed := template.Status.DesiredReplicas - template.Status.ReadyReplicas
    if utilization.SoftLimitExceeded {
        template.SetCondition(ConditionTypeResourcesAvailable, metav1.ConditionFalse,
            "BelowSoftLimit", "Estimated capacity below soft limit")
    } else if utilization.EstimatedVMCapacity >= template.Status.DesiredReplicas {
        template.SetCondition(ConditionTypeResourcesAvailable, metav1.ConditionTrue,
            "SufficientResources", fmt.Sprintf("Can create %d VMs", utilization.EstimatedVMCapacity))
    } else {
        template.SetCondition(ConditionTypeResourcesAvailable, metav1.ConditionFalse,
            "InsufficientResources", fmt.Sprintf("Can only create %d VMs but need %d",
                utilization.EstimatedVMCapacity, needed))
    }

    // Record metrics
    if r.Metrics != nil {
        r.Metrics.RecordDatastoreUtilization(...)
        r.Metrics.RecordComputeUtilization(...)
        r.Metrics.RecordEstimatedVMCapacity(...)
        r.Metrics.RecordResourceValidation(...)
    }

    return nil
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:806-970`

**Polling Schedule**:
```go
// controllers/vmwarenodepooltemplate_controller.go:784
func (r *Reconciler) shouldPollResources(template *Template) bool {
    // Always poll if never polled before
    if template.Status.ResourceUtilization == nil {
        return true
    }

    // Get polling interval (default 5 minutes)
    pollingInterval := 5 * time.Minute
    if template.Spec.ResourcePollingInterval != nil {
        pollingInterval = template.Spec.ResourcePollingInterval.Duration
        if pollingInterval < time.Minute {
            pollingInterval = time.Minute  // Enforce minimum
        }
    }

    // Poll if enough time has passed
    timeSinceLastPoll := time.Since(template.Status.ResourceUtilization.LastUpdated.Time)
    return timeSinceLastPoll >= pollingInterval
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:784-803`

### Watch Configuration and Event Triggers

```go
// controllers/vmwarenodepooltemplate_controller.go:688
func (r *Reconciler) SetupWithManager(mgr ctrl.Manager) error {
    builder := ctrl.NewControllerManagedBy(mgr).
        For(&vmwarev1alpha1.VMwareNodePoolTemplate{})

    // Watch Agents
    // Trigger 1: Reconcile Agent itself (for finalizer)
    // Trigger 2: Reconcile Template (for status updates)
    agentGVK := schema.GroupVersionKind{
        Group:   "agent-install.openshift.io",
        Version: "v1beta1",
        Kind:    "Agent",
    }
    builder = builder.
        Watches(&agentGVK, &handler.EnqueueRequestForObject{}).
        Watches(&agentGVK, handler.EnqueueRequestsFromMapFunc(r.mapAgentToTemplates))

    // Watch NodePools
    // Trigger: Reconcile Templates that reference this NodePool
    nodePoolGVK := schema.GroupVersionKind{
        Group:   "hypershift.openshift.io",
        Version: "v1beta1",
        Kind:    "NodePool",
    }
    builder = builder.
        Watches(&nodePoolGVK, handler.EnqueueRequestsFromMapFunc(r.mapNodePoolToTemplates))

    return builder.Complete(r)
}

func (r *Reconciler) mapAgentToTemplates(ctx context.Context, obj client.Object) []reconcile.Request {
    agent := obj.(*unstructured.Unstructured)

    // Find template name from label
    templateName := agent.GetLabels()["vmware.hcp/managed-by"]
    if templateName == "" {
        return nil
    }

    return []reconcile.Request{{
        NamespacedName: client.ObjectKey{
            Name:      templateName,
            Namespace: agent.GetNamespace(),
        },
    }}
}

func (r *Reconciler) mapNodePoolToTemplates(ctx context.Context, obj client.Object) []reconcile.Request {
    nodePool := obj.(*unstructured.Unstructured)

    // Find all templates that reference this NodePool
    templateList := &vmwarev1alpha1.VMwareNodePoolTemplateList{}
    r.List(ctx, templateList, client.InNamespace(nodePool.GetNamespace()))

    var requests []reconcile.Request
    for _, template := range templateList.Items {
        if template.Spec.NodePoolRef != nil && template.Spec.NodePoolRef.Name == nodePool.GetName() {
            requests = append(requests, reconcile.Request{
                NamespacedName: client.ObjectKey{
                    Name:      template.Name,
                    Namespace: template.Namespace,
                },
            })
        }
    }

    return requests
}
```

**Reference**: `controllers/vmwarenodepooltemplate_controller.go:688-729`, `controllers/vmwarenodepooltemplate_controller.go:638-686`

**Reconciliation Triggers**:
1. **Template change**: Spec update, creation, deletion
2. **Agent change**: Creation, update, deletion (triggers template reconciliation)
3. **NodePool change**: Replica count change, deletion
4. **Periodic**: Every `requeueAfterSuccess` (5 minutes default)

---

## Swimlane Diagrams

### Diagram 1: VM Creation and Agent Registration

```swimlanes
title: VM Creation and Agent Registration Flow

User -> NodePool Controller: Create NodePool\n(replicas: 3)
User -> VMwareNodePoolTemplate Controller: Create VMwareNodePoolTemplate\n(referencing NodePool)

VMwareNodePoolTemplate Controller -> NodePool: Read replicas
NodePool --> VMwareNodePoolTemplate Controller: replicas: 3

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate Controller: Calculate diff\n3 - 0 = 3 VMs to create

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate Controller: Check MaxVMs limit (50) ✓

VMwareNodePoolTemplate Controller -> vSphere: Upload/Prepare Agent ISO
vSphere --> VMwareNodePoolTemplate Controller: ISO ready

VMwareNodePoolTemplate Controller -> vSphere: Create VM 1\n(workers-n01)\nTag: clusters/workers-vmware\nAttach ISO\nPower on
vSphere --> VMwareNodePoolTemplate Controller: VM created\nUUID: 421234

VMwareNodePoolTemplate Controller -> vSphere: Create VM 2\n(workers-n02)
vSphere --> VMwareNodePoolTemplate Controller: VM created\nUUID: 421235

VMwareNodePoolTemplate Controller -> vSphere: Create VM 3\n(workers-n03)
vSphere --> VMwareNodePoolTemplate Controller: VM created\nUUID: 421236

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate Controller: Update status:\ncurrentReplicas: 3

vSphere -> Agent ISO: VM boots
Agent ISO -> Agent ISO: Discover hardware\nUUID: 421234

Agent ISO -> Agent CR: Register Agent
Agent CR --> Agent ISO: Agent created

VMwareNodePoolTemplate Controller -> Agent CR: List Agents in namespace
Agent CR --> VMwareNodePoolTemplate Controller: Found agents

VMwareNodePoolTemplate Controller -> Agent CR: Match UUID 421234\nApply labels:\n- nodepool: my-cluster-workers\n- vmware.hcp/managed-by: workers\nAdd finalizer: agent-vm-cleanup\nSet approved: true\nSet hostname: workers-n01

Agent CR --> VMwareNodePoolTemplate Controller: Agent updated

NodePool Controller -> Agent CR: Find Agents with\nlabel: nodepool=my-cluster-workers
Agent CR --> NodePool Controller: Found matching agents

NodePool Controller -> Agent CR: Bind Agent to NodePool
NodePool Controller -> Agent CR: Install OpenShift

NodePool Controller -> Cluster: Node joins cluster ✓
```

### Diagram 2: Scale Down and VM Cleanup

```swimlanes
title: Scale Down and VM Cleanup Flow

User -> NodePool: Update replicas: 3 → 1

NodePool -> NodePool Controller: Replica change detected
NodePool Controller -> NodePool Controller: Determine which 2 Agents to unbind

NodePool Controller -> Agent CR (1): Mark Unbinding: true
NodePool Controller -> Agent CR (1): Drain node
NodePool Controller -> Agent CR (1): Delete Agent

Agent CR (1) -> VMwareNodePoolTemplate Controller: Deletion intercepted\n(finalizer handler)

VMwareNodePoolTemplate Controller -> Agent CR (1): Read annotations:\n- VM UUID: 421234\n- Template: clusters/workers\n- Datacenter: DC1\n- Credentials: vsphere-credentials

VMwareNodePoolTemplate Controller -> vSphere: Connect using credentials
vSphere --> VMwareNodePoolTemplate Controller: Connected

VMwareNodePoolTemplate Controller -> vSphere: Find VM by UUID (421234)
vSphere --> VMwareNodePoolTemplate Controller: VM found: workers-n01

VMwareNodePoolTemplate Controller -> vSphere: Validate ownership tag\nExpected: clusters/workers
vSphere --> VMwareNodePoolTemplate Controller: Ownership validated ✓

VMwareNodePoolTemplate Controller -> vSphere: Power off VM
vSphere --> VMwareNodePoolTemplate Controller: VM powered off

VMwareNodePoolTemplate Controller -> vSphere: Delete VM
vSphere --> VMwareNodePoolTemplate Controller: VM deleted

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate: Update status:\nRemove VM from vmStatus\ncurrentReplicas: 2

VMwareNodePoolTemplate Controller -> Agent CR (1): Remove finalizer
Agent CR (1) --> NodePool Controller: Agent deletion completes

NodePool Controller -> Agent CR (2): [Repeat for second agent]

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate Controller: Periodic reconcile:\nList VMs in vSphere

vSphere --> VMwareNodePoolTemplate Controller: 1 VM (workers-n03)

VMwareNodePoolTemplate Controller -> NodePool: Read replicas
NodePool --> VMwareNodePoolTemplate Controller: replicas: 1

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate Controller: Diff: 1 - 1 = 0 ✓ In sync

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate: Update status:\ncurrentReplicas: 1
```

### Diagram 3: Template Deletion and Cleanup

```swimlanes
title: Template Deletion and Complete Infrastructure Cleanup

User -> VMwareNodePoolTemplate: Delete Template

Kubernetes -> VMwareNodePoolTemplate Controller: Deletion timestamp set\nFinalizer present

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate Controller: reconcileDelete() called\nSet desiredReplicas: 0

VMwareNodePoolTemplate Controller -> vSphere: Connect to vSphere
vSphere --> VMwareNodePoolTemplate Controller: Connected

VMwareNodePoolTemplate Controller -> vSphere: List all VMs with\nownership tag: clusters/workers
vSphere --> VMwareNodePoolTemplate Controller: Found 3 VMs

VMwareNodePoolTemplate Controller -> vSphere: Power off VM 1
VMwareNodePoolTemplate Controller -> vSphere: Delete VM 1
vSphere --> VMwareNodePoolTemplate Controller: VM 1 deleted

VMwareNodePoolTemplate Controller -> vSphere: Power off VM 2
VMwareNodePoolTemplate Controller -> vSphere: Delete VM 2
vSphere --> VMwareNodePoolTemplate Controller: VM 2 deleted

VMwareNodePoolTemplate Controller -> vSphere: Power off VM 3
VMwareNodePoolTemplate Controller -> vSphere: Delete VM 3
vSphere --> VMwareNodePoolTemplate Controller: VM 3 deleted

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate: Update status:\ncurrentReplicas: 0

VMwareNodePoolTemplate Controller -> Agent CR: List all Agents with\nannotation: template=clusters/workers
Agent CR --> VMwareNodePoolTemplate Controller: Found 3 agents

VMwareNodePoolTemplate Controller -> Agent CR (1): Remove finalizer
VMwareNodePoolTemplate Controller -> Agent CR (1): Delete Agent
Agent CR (1) --> VMwareNodePoolTemplate Controller: Agent 1 deleted

VMwareNodePoolTemplate Controller -> Agent CR (2): Remove finalizer
VMwareNodePoolTemplate Controller -> Agent CR (2): Delete Agent
Agent CR (2) --> VMwareNodePoolTemplate Controller: Agent 2 deleted

VMwareNodePoolTemplate Controller -> Agent CR (3): Remove finalizer
VMwareNodePoolTemplate Controller -> Agent CR (3): Delete Agent
Agent CR (3) --> VMwareNodePoolTemplate Controller: Agent 3 deleted

VMwareNodePoolTemplate Controller -> Secret: Remove finalizer\n(secret-in-use)
Secret --> VMwareNodePoolTemplate Controller: Finalizer removed

VMwareNodePoolTemplate Controller -> VMwareNodePoolTemplate: Remove finalizer\n(template finalizer)
VMwareNodePoolTemplate --> Kubernetes: Deletion proceeds ✓

Kubernetes -> VMwareNodePoolTemplate: Template deleted
```

---

## Platform Abstraction Guide

### Platform-Agnostic Interface

To implement this pattern for another platform (AWS, Azure, bare metal, etc.), implement this interface:

```go
// pkg/infrastructure/provider.go

package infrastructure

import "context"

// Provider abstracts infrastructure platforms for HCP Agent deployments
type Provider interface {
    // Instance Lifecycle
    CreateInstance(ctx context.Context, spec InstanceSpec) (*Instance, error)
    DeleteInstance(ctx context.Context, instanceID string) error
    ListInstances(ctx context.Context, filter InstanceFilter) ([]*Instance, error)
    GetInstance(ctx context.Context, instanceID string) (*Instance, error)

    // Boot Media Management
    PrepareBootMedia(ctx context.Context, isoConfig ISOConfig) (string, error)
    AttachBootMedia(ctx context.Context, instanceID string, mediaPath string) error

    // Hardware Identification (for Agent matching)
    GetHardwareIdentifiers(ctx context.Context, instanceID string) (*HardwareIdentifiers, error)

    // Resource Monitoring (for capacity planning)
    GetResourceUtilization(ctx context.Context, spec ResourceSpec) (*ResourceUtilization, error)
    ValidateResources(ctx context.Context, spec ResourceSpec) (*ResourceValidation, error)

    // Ownership Tracking (for safety)
    SetOwnershipTags(ctx context.Context, instanceID string, tags map[string]string) error
    GetOwnershipTags(ctx context.Context, instanceID string) (map[string]string, error)
    ValidateOwnership(ctx context.Context, instanceID string, expectedOwner string) error
}

// InstanceSpec defines desired instance configuration
type InstanceSpec struct {
    Name            string
    CPUs            int32
    MemoryMB        int64
    DiskSizeGB      int64
    NetworkName     string
    BootMediaPath   string
    OwnershipTags   map[string]string
    ExtraConfig     map[string]string
}

// Instance represents a created infrastructure instance
type Instance struct {
    ID              string
    Name            string
    State           string  // "running", "stopped", "pending"
    HardwareID      HardwareIdentifiers
    OwnershipTags   map[string]string
}

// HardwareIdentifiers for Agent matching
type HardwareIdentifiers struct {
    UUID         string  // Primary identifier
    SerialNumber string  // Secondary identifier
    MACAddress   string  // Tertiary identifier
}

// ISOConfig defines how to obtain boot media
type ISOConfig struct {
    Type          string  // "datastore", "url", "s3", "blob"
    Path          string  // Local path or URL
    UploadName    string  // Name for uploaded media
}

// ResourceUtilization tracks capacity
type ResourceUtilization struct {
    // Storage
    TotalStorageGB     int64
    AvailableStorageGB int64

    // Compute
    TotalCPUCores      int64
    AvailableCPUCores  int64
    TotalMemoryMB      int64
    AvailableMemoryMB  int64

    // Capacity Estimation
    EstimatedCapacity  int32  // Number of VMs that can be created

    // Metadata
    LastUpdated        time.Time
}

// ResourceValidation checks if resources exist
type ResourceValidation struct {
    DatacenterExists   bool
    ClusterExists      bool
    NetworkExists      bool
    StorageExists      bool
    ValidationMessage  string
}

// InstanceFilter for listing instances
type InstanceFilter struct {
    OwnershipTags map[string]string
    NamePrefix    string
    State         string
}
```

### VMware Implementation (Reference)

```go
// pkg/infrastructure/vmware/provider.go

package vmware

import (
    "context"
    "fmt"
    "github.com/vmware/govmomi"
    "github.com/example/vmware-hcp-agent-companion/pkg/infrastructure"
)

type VMwareProvider struct {
    client     *govmomi.Client
    datacenter string
}

func NewVMwareProvider(ctx context.Context, config VMwareConfig) (*VMwareProvider, error) {
    client, err := govmomi.NewClient(ctx, config.URL, config.Insecure)
    if err != nil {
        return nil, err
    }

    if err := client.Login(ctx, config.Username, config.Password); err != nil {
        return nil, err
    }

    return &VMwareProvider{
        client:     client,
        datacenter: config.Datacenter,
    }, nil
}

func (p *VMwareProvider) CreateInstance(ctx context.Context, spec infrastructure.InstanceSpec) (*infrastructure.Instance, error) {
    // 1. Find resource pool
    resourcePool, err := p.findResourcePool(ctx, spec.ResourcePool)
    if err != nil {
        return nil, fmt.Errorf("failed to find resource pool: %w", err)
    }

    // 2. Find folder
    folder, err := p.findFolder(ctx, spec.Folder)
    if err != nil {
        return nil, fmt.Errorf("failed to find folder: %w", err)
    }

    // 3. Build VM config with ownership tags embedded
    extraConfig := make(map[string]string)
    for k, v := range spec.ExtraConfig {
        extraConfig[k] = v
    }
    for k, v := range spec.OwnershipTags {
        extraConfig[fmt.Sprintf("guestinfo.vmware-hcp.%s", k)] = v
    }

    vmSpec := &types.VirtualMachineConfigSpec{
        Name:     spec.Name,
        NumCPUs:  spec.CPUs,
        MemoryMB: spec.MemoryMB,
        ExtraConfig: convertToExtraConfig(extraConfig),
        // ... disk, network, etc.
    }

    // 4. Create VM
    task, err := folder.CreateVM(ctx, vmSpec, resourcePool, nil)
    if err != nil {
        return nil, err
    }

    if err := task.Wait(ctx); err != nil {
        return nil, err
    }

    vm := task.Info().Result.(types.ManagedObjectReference)

    // 5. Attach boot media
    if spec.BootMediaPath != "" {
        if err := p.AttachBootMedia(ctx, vm.Value, spec.BootMediaPath); err != nil {
            return nil, err
        }
    }

    // 6. Power on
    powerTask, err := vm.PowerOn(ctx)
    if err != nil {
        return nil, err
    }

    if err := powerTask.Wait(ctx); err != nil {
        return nil, err
    }

    // 7. Get hardware identifiers
    hwID, err := p.GetHardwareIdentifiers(ctx, vm.Value)
    if err != nil {
        return nil, err
    }

    return &infrastructure.Instance{
        ID:            vm.Value,
        Name:          spec.Name,
        State:         "running",
        HardwareID:    *hwID,
        OwnershipTags: spec.OwnershipTags,
    }, nil
}

func (p *VMwareProvider) GetHardwareIdentifiers(ctx context.Context, instanceID string) (*infrastructure.HardwareIdentifiers, error) {
    vm := object.NewVirtualMachine(p.client.Client, types.ManagedObjectReference{
        Type:  "VirtualMachine",
        Value: instanceID,
    })

    var vmMo mo.VirtualMachine
    if err := vm.Properties(ctx, vm.Reference(), []string{"config"}, &vmMo); err != nil {
        return nil, err
    }

    uuid := vmMo.Config.Uuid
    serialNumber := convertUUIDToVMwareSerial(uuid)

    return &infrastructure.HardwareIdentifiers{
        UUID:         uuid,
        SerialNumber: serialNumber,
    }, nil
}

func (p *VMwareProvider) ValidateOwnership(ctx context.Context, instanceID string, expectedOwner string) error {
    tags, err := p.GetOwnershipTags(ctx, instanceID)
    if err != nil {
        return err
    }

    actualOwner := tags["template"]
    if actualOwner == "" {
        return fmt.Errorf("VM has no ownership tag")
    }

    if actualOwner != expectedOwner {
        return fmt.Errorf("ownership mismatch: expected %s, got %s", expectedOwner, actualOwner)
    }

    return nil
}

func (p *VMwareProvider) GetResourceUtilization(ctx context.Context, spec infrastructure.ResourceSpec) (*infrastructure.ResourceUtilization, error) {
    // Get cluster or resource pool stats
    cluster, err := p.findCluster(ctx, spec.ClusterName)
    if err != nil {
        return nil, err
    }

    var clusterMo mo.ClusterComputeResource
    if err := cluster.Properties(ctx, cluster.Reference(),
        []string{"summary", "datastore"}, &clusterMo); err != nil {
        return nil, err
    }

    // CPU and Memory
    cpuTotalMhz := clusterMo.Summary.TotalCpu
    cpuUsedMhz := clusterMo.Summary.TotalCpu - clusterMo.Summary.EffectiveCpu
    cpuAvailableMhz := clusterMo.Summary.EffectiveCpu

    memoryTotalMb := clusterMo.Summary.TotalMemory / (1024 * 1024)
    memoryUsedMb := (clusterMo.Summary.TotalMemory - clusterMo.Summary.EffectiveMemory) / (1024 * 1024)
    memoryAvailableMb := clusterMo.Summary.EffectiveMemory / (1024 * 1024)

    // Datastore
    datastore, err := p.findDatastore(ctx, spec.DatastoreName)
    if err != nil {
        return nil, err
    }

    var dsMo mo.Datastore
    if err := datastore.Properties(ctx, datastore.Reference(),
        []string{"summary"}, &dsMo); err != nil {
        return nil, err
    }

    storageCapacityGB := dsMo.Summary.Capacity / (1024 * 1024 * 1024)
    storageFreeGB := dsMo.Summary.FreeSpace / (1024 * 1024 * 1024)

    // Estimate capacity
    storageCapacity := storageFreeGB / spec.DiskSizeGB
    cpuCapacity := cpuAvailableMhz / (spec.NumCPUs * 2000)  // Assume 2GHz per core
    memoryCapacity := memoryAvailableMb / spec.MemoryMB

    estimatedCapacity := min(storageCapacity, cpuCapacity, memoryCapacity)

    return &infrastructure.ResourceUtilization{
        TotalStorageGB:     storageCapacityGB,
        AvailableStorageGB: storageFreeGB,
        TotalCPUCores:      cpuTotalMhz / 2000,
        AvailableCPUCores:  cpuAvailableMhz / 2000,
        TotalMemoryMB:      memoryTotalMb,
        AvailableMemoryMB:  memoryAvailableMb,
        EstimatedCapacity:  int32(estimatedCapacity),
        LastUpdated:        time.Now(),
    }, nil
}
```

### AWS EC2 Implementation (Example)

```go
// pkg/infrastructure/aws/provider.go

package aws

import (
    "context"
    "encoding/base64"
    "fmt"
    "github.com/aws/aws-sdk-go-v2/config"
    "github.com/aws/aws-sdk-go-v2/service/ec2"
    "github.com/aws/aws-sdk-go-v2/service/s3"
    "github.com/example/vmware-hcp-agent-companion/pkg/infrastructure"
)

type AWSProvider struct {
    ec2Client *ec2.Client
    s3Client  *s3.Client
    config    AWSConfig
}

func NewAWSProvider(ctx context.Context, awsConfig AWSConfig) (*AWSProvider, error) {
    cfg, err := config.LoadDefaultConfig(ctx, config.WithRegion(awsConfig.Region))
    if err != nil {
        return nil, err
    }

    return &AWSProvider{
        ec2Client: ec2.NewFromConfig(cfg),
        s3Client:  s3.NewFromConfig(cfg),
        config:    awsConfig,
    }, nil
}

func (p *AWSProvider) CreateInstance(ctx context.Context, spec infrastructure.InstanceSpec) (*infrastructure.Instance, error) {
    // 1. Ensure boot media is available in S3
    isoURL, err := p.ensureISOInS3(ctx, spec.BootMediaPath)
    if err != nil {
        return nil, fmt.Errorf("failed to prepare ISO: %w", err)
    }

    // 2. Generate user-data that downloads ISO and kexecs into it
    userData := p.generateUserData(isoURL, spec)
    userDataEncoded := base64.StdEncoding.EncodeToString([]byte(userData))

    // 3. Convert ownership tags to EC2 tags
    tags := []types.Tag{}
    for k, v := range spec.OwnershipTags {
        tags = append(tags, types.Tag{
            Key:   aws.String(fmt.Sprintf("hcp-agent/%s", k)),
            Value: aws.String(v),
        })
    }
    tags = append(tags, types.Tag{
        Key:   aws.String("Name"),
        Value: aws.String(spec.Name),
    })

    // 4. Map CPUs to instance type
    instanceType := p.mapCPUToInstanceType(spec.CPUs, spec.MemoryMB)

    // 5. Create EC2 instance
    runInput := &ec2.RunInstancesInput{
        ImageId:      aws.String(p.config.BaseAMI),
        InstanceType: types.InstanceType(instanceType),
        MinCount:     aws.Int32(1),
        MaxCount:     aws.Int32(1),
        UserData:     aws.String(userDataEncoded),
        SubnetId:     aws.String(spec.SubnetID),
        SecurityGroupIds: []string{p.config.SecurityGroupID},
        BlockDeviceMappings: []types.BlockDeviceMapping{{
            DeviceName: aws.String("/dev/sda1"),
            Ebs: &types.EbsBlockDevice{
                VolumeSize: aws.Int32(int32(spec.DiskSizeGB)),
                VolumeType: types.VolumeTypeGp3,
            },
        }},
        TagSpecifications: []types.TagSpecification{{
            ResourceType: types.ResourceTypeInstance,
            Tags:         tags,
        }},
    }

    runResult, err := p.ec2Client.RunInstances(ctx, runInput)
    if err != nil {
        return nil, fmt.Errorf("failed to run instance: %w", err)
    }

    instance := runResult.Instances[0]
    instanceID := *instance.InstanceId

    // 6. Wait for instance to be running
    waiter := ec2.NewInstanceRunningWaiter(p.ec2Client)
    if err := waiter.Wait(ctx, &ec2.DescribeInstancesInput{
        InstanceIds: []string{instanceID},
    }, 5*time.Minute); err != nil {
        return nil, fmt.Errorf("failed to wait for instance: %w", err)
    }

    // 7. Get hardware identifiers
    hwID, err := p.GetHardwareIdentifiers(ctx, instanceID)
    if err != nil {
        return nil, err
    }

    return &infrastructure.Instance{
        ID:            instanceID,
        Name:          spec.Name,
        State:         "running",
        HardwareID:    *hwID,
        OwnershipTags: spec.OwnershipTags,
    }, nil
}

func (p *AWSProvider) generateUserData(isoURL string, spec infrastructure.InstanceSpec) string {
    return fmt.Sprintf(`#!/bin/bash
set -e

# Download Agent ISO from S3
curl -o /tmp/agent.iso '%s'

# Mount ISO
mkdir -p /mnt/agent-iso
mount -o loop /tmp/agent.iso /mnt/agent-iso

# Extract kernel and initrd
cp /mnt/agent-iso/images/vmlinuz /tmp/
cp /mnt/agent-iso/images/initrd.img /tmp/

# Build kernel command line
CMDLINE="rd.neednet=1 console=tty0 console=ttyS0"

# Kexec into Agent ISO
kexec -l /tmp/vmlinuz --initrd=/tmp/initrd.img --command-line="$CMDLINE"
kexec -e
`, isoURL)
}

func (p *AWSProvider) GetHardwareIdentifiers(ctx context.Context, instanceID string) (*infrastructure.HardwareIdentifiers, error) {
    // Describe instance to get identifiers
    describeInput := &ec2.DescribeInstancesInput{
        InstanceIds: []string{instanceID},
    }

    result, err := p.ec2Client.DescribeInstances(ctx, describeInput)
    if err != nil {
        return nil, err
    }

    if len(result.Reservations) == 0 || len(result.Reservations[0].Instances) == 0 {
        return nil, fmt.Errorf("instance not found")
    }

    instance := result.Reservations[0].Instances[0]

    // In AWS:
    // - UUID: instance ID (primary match)
    // - SerialNumber: from instance metadata (secondary match)
    // - MACAddress: from first network interface (tertiary match)

    serialNumber := ""
    if instance.Platform != types.PlatformValuesWindows {
        // For Linux instances, serial number can be derived from instance ID
        serialNumber = fmt.Sprintf("ec2-%s", instanceID)
    }

    macAddress := ""
    if len(instance.NetworkInterfaces) > 0 {
        macAddress = *instance.NetworkInterfaces[0].MacAddress
    }

    return &infrastructure.HardwareIdentifiers{
        UUID:         instanceID,
        SerialNumber: serialNumber,
        MACAddress:   macAddress,
    }, nil
}

func (p *AWSProvider) GetResourceUtilization(ctx context.Context, spec infrastructure.ResourceSpec) (*infrastructure.ResourceUtilization, error) {
    // Query AWS Service Quotas API for limits
    // For simplicity, using hard-coded limits here

    // This would query:
    // - EC2 instance limits (vCPU, instance count)
    // - EBS volume limits (IOPS, throughput, storage)
    // - VPC limits (network interfaces, IPs)

    return &infrastructure.ResourceUtilization{
        TotalStorageGB:     10000,  // From EBS quota
        AvailableStorageGB: 5000,
        TotalCPUCores:      1000,   // From vCPU quota
        AvailableCPUCores:  500,
        TotalMemoryMB:      2048000,
        AvailableMemoryMB:  1024000,
        EstimatedCapacity:  50,
        LastUpdated:        time.Now(),
    }, nil
}

func (p *AWSProvider) ValidateOwnership(ctx context.Context, instanceID string, expectedOwner string) error {
    tags, err := p.GetOwnershipTags(ctx, instanceID)
    if err != nil {
        return err
    }

    actualOwner := tags["template"]
    if actualOwner == "" {
        return fmt.Errorf("instance has no ownership tag")
    }

    if actualOwner != expectedOwner {
        return fmt.Errorf("ownership mismatch: expected %s, got %s", expectedOwner, actualOwner)
    }

    return nil
}
```

### Platform-Specific CRD Structure

Each platform has its own CRD with platform-specific fields:

```yaml
# VMware CRD (existing)
apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1
kind: VMwareNodePoolTemplate
spec:
  # Platform-specific
  vmTemplate:
    datacenter: DC1
    cluster: Cluster1
    resourcePool: pool1
    datastore: datastore1
    folder: /HCP/workers

  # Common fields
  nodePoolRef:
    name: my-nodepool
  agentISO:
    type: datastore
    datastorePath: "[datastore1] iso/agent.iso"
  agentLabelSelector:
    nodepool: my-nodepool
  quota:
    maxVms: 50

---
# AWS CRD (example)
apiVersion: aws.hcp.open-cluster-management.io/v1alpha1
kind: AWSNodePoolTemplate
spec:
  # Platform-specific
  region: us-east-1
  availabilityZone: us-east-1a
  instanceType: m5.2xlarge
  ami: ami-xxxxx
  subnetId: subnet-xxxxx
  securityGroupId: sg-xxxxx
  iamInstanceProfile: hcp-agent-profile

  # Common fields
  nodePoolRef:
    name: my-nodepool
  agentISO:
    type: s3
    s3Bucket: my-bucket
    s3Key: iso/agent.iso
  agentLabelSelector:
    nodepool: my-nodepool
  quota:
    maxVms: 50

---
# Bare Metal CRD (example)
apiVersion: baremetal.hcp.open-cluster-management.io/v1alpha1
kind: BareMetalNodePoolTemplate
spec:
  # Platform-specific
  hardwareSelector:
    matchLabels:
      location: datacenter-1
      rack: rack-a
  provisioningBackend: tinkerbell  # or "ironic"
  osImageURL: http://mirror/rhcos.iso

  # Common fields
  nodePoolRef:
    name: my-nodepool
  agentISO:
    type: http
    url: http://assisted-service/agent.iso
  agentLabelSelector:
    nodepool: my-nodepool
  quota:
    maxVms: 20
```

### Controller Code Structure

The controller can be largely shared across platforms:

```
controllers/
├── nodepool_template_controller.go  # Platform-agnostic reconciliation
│   ├── reconcileNormal()             # Uses Provider interface
│   ├── reconcileAgents()             # Fully shared
│   ├── reconcileDelete()             # Uses Provider interface
│   └── reconcileAgentFinalizer()     # Fully shared
│
├── vmware/
│   └── vmware_controller.go          # VMware-specific setup
│       └── SetupWithManager()         # Registers VMwareNodePoolTemplate
│
├── aws/
│   └── aws_controller.go              # AWS-specific setup
│       └── SetupWithManager()         # Registers AWSNodePoolTemplate
│
└── baremetal/
    └── baremetal_controller.go        # Bare metal-specific setup
        └── SetupWithManager()         # Registers BareMetalNodePoolTemplate

pkg/infrastructure/
├── provider.go                        # Provider interface
├── vmware/
│   └── provider.go                    # VMware implementation
├── aws/
│   └── provider.go                    # AWS implementation
└── baremetal/
    └── provider.go                    # Bare metal implementation
```

### Key Abstraction Points

1. **Instance Creation**: Replace vSphere `CreateVM` with provider-specific API
2. **Boot Media**: Replace vSphere datastore ISO with S3, Azure Blob, HTTP, etc.
3. **Hardware Identifiers**: Map platform UUID/serial to Agent inventory fields
4. **Ownership Tags**: Use platform tagging mechanism (EC2 tags, Azure tags, etc.)
5. **Resource Monitoring**: Query platform quotas/limits instead of vSphere stats

**Critical Pattern**: The Agent matching, labeling, finalizer logic, and NodePool integration remain **completely unchanged** across platforms. Only the infrastructure provisioning changes.

---

## Conclusion

This repository provides a **complete, production-ready reference implementation** for automating infrastructure provisioning for Red Hat HCP Agent-based deployments. The patterns demonstrated here—declarative infrastructure-as-code, Kubernetes-native reconciliation loops, cascading finalizers for safe cleanup, ownership validation for multi-tenancy, and platform abstraction—can be directly applied to any infrastructure provider.

### Key Takeaways

1. **CRD Relationships**: Template → NodePool (reads replicas) → VMs (creates) → Agents (labels) → NodePool (binds)
2. **Finalizers**: Three-tier strategy (Template, Agent, Secret) ensures complete, safe cleanup
3. **Labels**: Management labels + user labels + binding label (critical for scale-down detection)
4. **Reconciliation**: Single-pass, optimized loops with batched updates
5. **Ownership**: ExtraConfig tags in vSphere, annotations in Agents, validation on all operations
6. **Platform Abstraction**: Provider interface isolates platform-specific code

### Implementation Effort by Platform

| Platform | Estimated Effort | Primary Challenge |
|----------|------------------|-------------------|
| **VMware vSphere** | ✅ Complete | Reference implementation |
| **AWS EC2** | 2-3 weeks | ISO delivery via user-data + kexec |
| **Azure** | 2-3 weeks | Similar to AWS |
| **Google Cloud** | 2-3 weeks | Similar to AWS |
| **OpenStack** | 1-2 weeks | Native ISO attachment support |
| **Bare Metal (Tinkerbell)** | 2-4 weeks | Hardware inventory integration |
| **Bare Metal (Ironic)** | 2-4 weeks | PXE boot configuration |

### Next Steps for Platform Implementers

1. **Study this document and the VMware implementation**
2. **Implement the Provider interface** for your platform
3. **Create platform-specific CRD** with required fields
4. **Reuse 80%+ of controller code** (only platform provisioning changes)
5. **Test thoroughly**: Creation, scaling, deletion, failure scenarios
6. **Document platform-specific requirements**: Permissions, quotas, networking

The pattern is proven, tested, and ready for replication across any infrastructure platform capable of creating compute instances and booting from ISOs or network boot sources.
