# OpenShift AI/ML Operators Installation

This directory contains YAML manifests to install and configure:
1. Node Feature Operator (NFO) - for node feature discovery
2. NVIDIA GPU Operator - for GPU management
3. OpenShift AI 3.3 - AI/ML platform with LLamaStack and TrustyAI

## Prerequisites

- OpenShift 4.19+
- Cluster admin access
- OLM (Operator Lifecycle Manager) installed
- Access to Red Hat Operator catalogs

## Installation Order

Apply the manifests in order:

```bash
# 1. Install Node Feature Operator and create NFD instance
oc apply -f 01-node-feature-operator.yaml

# 2. Install NVIDIA GPU Operator and create ClusterPolicy
oc apply -f 02-nvidia-gpu-operator.yaml

# 3. Install OpenShift AI and create DSC with LLamaStack and TrustyAI
oc apply -f 03-openshift-ai.yaml
```

## Verification

```bash
# Check operator subscriptions
oc get subs -n openshift-operators | grep -E "nfo|gpu|rhods"

# Check NFD instance
oc get nfd -A

# Check GPU ClusterPolicy
oc get clusterpolicies.nvidia.com -A

# Check DSC instance
oc get dsc -A
```

## Component Details

### 1. Node Feature Operator
- **Namespace**: openshift-nfd
- **Instance**: NodeFeatureDiscovery (nfd-instance)
- **Purpose**: Discovers hardware features and labels nodes

### 2. NVIDIA GPU Operator
- **Namespace**: openshift-operators
- **Instance**: ClusterPolicy (gpu-cluster-policy)
- **Components**:
  - NVIDIA Driver (containerized)
  - Device Plugin
  - Container Toolkit
  - GPU Feature Discovery
  - DCGM Exporter (monitoring)

### 3. OpenShift AI 3.3
- **Namespace**: redhat-ods-applications
- **Instance**: DataScienceCluster (dsc-instance)
- **Components**:
  - Dashboard
  - KServe (model serving)
  - Data Science Pipelines
  - Workbenches (Jupyter)
  - TrustyAI (AI governance)
  - LLamaStack integration
  - Kueue (job scheduling)
  - CodeFlare (distributed training)

## Notes

1. **GPU Operator**: Adjust the `version` in ClusterPolicy to match your GPU driver requirements
2. **OpenShift AI**: The DSC configuration includes placeholder model storage URIs - update these for your environment
3. **TrustyAI**: Requires proper service mesh integration for full functionality
4. **LLamaStack**: May require additional configuration for your specific model deployment
