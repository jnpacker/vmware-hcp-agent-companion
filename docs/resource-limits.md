# VM Quota Limits

**Status:** Implemented
**Date:** 2025-11-28
**Version:** 2.0

## Overview

VM quota limits provide policy constraints for VM creation in VMwareNodePoolTemplate. The implementation uses a simple, pragmatic approach focused on VM count quotas while leveraging existing vSphere Resource Pool capabilities for CPU and memory enforcement.

## Implementation

### VMQuota Struct

VM quotas are configured at the top-level of `VMwareNodePoolTemplateSpec` under `quota`:

```go
type VMQuota struct {
    // MaxVMs - hard limit on VM count (blocks creation)
    MaxVMs *int32 `json:"maxVms,omitempty"`

    // SoftMaxVMs - soft limit that triggers warnings
    SoftMaxVMs *int32 `json:"softMaxVms,omitempty"`
}
```

### Design Rationale

#### Why Only VM Count Limits?

1. **Storage is Deterministic**
   - Total storage = `MaxVMs × DiskSizeGB`
   - No need for separate storage limits
   - All VMs from a template have identical disk size

2. **vSphere Handles CPU/Memory**
   - vSphere Resource Pools already enforce CPU/memory limits
   - Avoid duplication of enforcement mechanisms
   - Single source of truth for compute resources

3. **EstimatedVMCapacity Provides Visibility**
   - Status field shows how many VMs can be created
   - Factors in CPU, memory, and storage constraints
   - Users get awareness without application-level limits

4. **Simplicity**
   - Easy to understand and configure
   - No conflicting limit definitions
   - Defaults to unlimited (opt-in limits)

#### Hard vs Soft Limits

**MaxVMs (Hard Limit)**
- Blocks VM creation when reached
- Prevents operational issues from managing too many VMs
- Enforces storage quotas (vSphere doesn't do this)
- Example: `maxVms: 30` = never create more than 30 VMs

**SoftMaxVMs (Soft Limit)**
- Triggers warning condition when `EstimatedVMCapacity < SoftMaxVMs`
- Does not block VM creation
- Enables proactive capacity planning and alerting
- Example: `softMaxVms: 25` = warn when capacity drops below 25 VMs

## Configuration Examples

### Basic Hard Limit

```yaml
apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1
kind: VMwareNodePoolTemplate
metadata:
  name: worker-nodes
spec:
  vmTemplate:
    datacenter: "DC1"
    resourcePool: "workers"  # vSphere handles CPU/memory limits
    datastore: "datastore1"
    network: "VM Network"
    numCPUs: 8
    memoryMB: 16384
    diskSizeGB: 120

  quota:
    maxVms: 30  # Never create more than 30 VMs (3.6TB storage)
```

### Hard and Soft Limits

```yaml
apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1
kind: VMwareNodePoolTemplate
metadata:
  name: production-workers
spec:
  vmTemplate:
    datacenter: "DC1"
    datastore: "production-ssd"
    network: "Production"
    numCPUs: 16
    memoryMB: 32768
    diskSizeGB: 200

  quota:
    maxVms: 50       # Hard limit: 10TB storage max
    softMaxVms: 40   # Warning: alert when capacity < 40 VMs
```

### No Limits (Default)

```yaml
apiVersion: vmware.hcp.open-cluster-management.io/v1alpha1
kind: VMwareNodePoolTemplate
metadata:
  name: dev-workers
spec:
  vmTemplate:
    datacenter: "DC1"
    datastore: "dev-storage"
    network: "Dev"
    numCPUs: 4
    memoryMB: 8192
    diskSizeGB: 80

  # quota omitted = unlimited
```

## Validation

### Automatic Validation

The API validates VM quotas automatically:

1. **SoftMaxVMs ≤ MaxVMs**
   ```yaml
   quota:
     maxVms: 30
     softMaxVms: 35  # ERROR: softMaxVms cannot exceed maxVms
   ```

2. **Positive Values**
   ```yaml
   quota:
     maxVms: -10  # ERROR: maxVms must be greater than 0
   ```

3. **Nil Safety**
   - Omitted fields default to unlimited (nil)
   - Both fields are optional

### Helper Methods

```go
// Check if hard limit reached (blocks creation)
if quota.IsMaxVmsReached(currentVMs) {
    // Block VM creation
}

// Check if soft limit exceeded (warning only)
if quota.IsSoftLimitExceeded(estimatedCapacity) {
    // Set warning condition
    status.ResourceUtilization.SoftLimitExceeded = true
}

// Validate configuration
if err := quota.Validate(); err != nil {
    // Handle validation error
}
```

## Status Fields

### SoftLimitExceeded

The `ResourceUtilization` status includes a `SoftLimitExceeded` field:

```yaml
status:
  resourceUtilization:
    estimatedVMCapacity: 18
    softLimitExceeded: true  # Capacity (18) < SoftMaxVMs (25)
    # ... other fields
```

### Conditions

The controller sets conditions based on resource limits:

**MaxVMs Reached:**
```yaml
conditions:
- type: ResourcesAvailable
  status: "False"
  reason: MaxVMsReached
  message: "Maximum VM limit reached (30/30)"
```

**Soft Limit Exceeded:**
```yaml
conditions:
- type: ResourcesAvailable
  status: "False"
  reason: BelowSoftLimit
  message: "Estimated capacity (18 VMs) below soft limit (25 VMs)"
```

## Storage Calculation

Total storage consumption can be calculated from the template:

```
Total Storage = CurrentReplicas × DiskSizeGB
Max Storage   = MaxVMs × DiskSizeGB
```

Example:
```yaml
spec:
  vmTemplate:
    diskSizeGB: 120
  quota:
    maxVms: 30

# Maximum storage = 30 × 120 = 3,600 GB (3.6 TB)
```

## When to Use vSphere Resource Pools vs Application Limits

### Use vSphere Resource Pools For:
- **CPU limits** - vSphere handles this natively
- **Memory limits** - vSphere handles this natively
- **Reservations** - guaranteed resources
- **Shares** - relative priority between workloads

### Use Application-Level Quotas For:
- **VM count quotas** - operational safety and policy enforcement
- **Storage quotas** - vSphere Resource Pools don't limit storage
- **Soft limits** - early warning and capacity planning
- **Multi-tenant fair-share** (future enhancement)

## Future Enhancements

### Potential Phase 2 Features

If multi-tenancy or advanced quota requirements emerge:

1. **CPU/Memory Quotas**
   ```go
   type VMQuota struct {
       MaxVMs            *int32 `json:"maxVms,omitempty"`
       SoftMaxVMs        *int32 `json:"softMaxVms,omitempty"`
       MaxTotalCPUs      *int32 `json:"maxTotalCPUs,omitempty"`      // Future
       MaxTotalMemoryGB  *int64 `json:"maxTotalMemoryGB,omitempty"`  // Future
   }
   ```

2. **Namespace-Level Quotas**
   - Aggregate limits across all templates in a namespace
   - New CRD: `VMwareResourceQuota`
   - Fair-share enforcement between teams

3. **Resource Pool Sync**
   - Auto-sync limits from vSphere Resource Pools
   - Keep application and infrastructure aligned

4. **Cost-Based Limits**
   - Track cost instead of raw resources
   - FinOps integration

## VMware Overcommitment Considerations

VMware allows overcommitment of CPU, memory, and storage:

- **CPU**: Can be heavily oversubscribed (common practice)
- **Memory**: Can be overcommitted with memory ballooning/compression
- **Storage**: Thin provisioning allows overcommitment

**Current Implementation:**
- Application quotas focus on VM count (simple, predictable)
- vSphere Resource Pools handle overcommitment policies
- `EstimatedVMCapacity` shows realistic capacity based on current utilization

**Future Consideration:**
If overcommitment ratios need to be factored into application-level quotas, this can be added as an optional configuration:

```go
type VMQuota struct {
    MaxVMs               *int32   `json:"maxVms,omitempty"`
    SoftMaxVMs           *int32   `json:"softMaxVms,omitempty"`
    CPUOvercommitRatio   *float64 `json:"cpuOvercommitRatio,omitempty"`    // Future
    MemoryOvercommitRatio *float64 `json:"memoryOvercommitRatio,omitempty"` // Future
}
```

This is not currently implemented to maintain simplicity.

## Why Quota is Top-Level, Not in vmTemplate

The `quota` field is intentionally placed at the top level of the spec, parallel to `vmTemplate`, rather than nested within it:

**Separation of Concerns:**
- `vmTemplate` defines **HOW** to create each VM (CPU, memory, disk, network settings)
- `quota` defines **HOW MANY** VMs can be created (policy constraint)

**Semantic Clarity:**
- Quota is a policy constraint on the template's behavior, not a VM specification
- Similar to Kubernetes patterns where `ResourceQuota` is separate from `Pod` templates

**Relationship to Desired State:**
- NodePool's `spec.replicas` (or template's `spec.replicas` in test mode) defines desired count
- `spec.quota.maxVms` enforces an upper bound, regardless of desired count
- The template will create `min(desired, quota.maxVms)` VMs

## References

- Implementation: `api/v1alpha1/vmwarenodepooltemplate_types.go`
- Type definition: `VMQuota` struct
- Validation methods: `Validate()`, `IsMaxVmsReached()`, `IsSoftLimitExceeded()`
- Status tracking: `ResourceUtilization.SoftLimitExceeded`
- vSphere Resource Pools: https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-resource-management/
