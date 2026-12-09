# Cohere North 2
## Documentation
Cohere North on a single DGX spark with 128G as it was an advertised option in https://cohere.com/blog/cohere-sovereign-ai-nvidia

Private docs
- https://private.docs.cohere.com/docs/get-started/north-user-guide
- https://private.docs.cohere.com/docs/admin/overview
- https://private.docs.cohere.com/docs/security
- https://private.docs.cohere.com/reference/overview
- https://private.docs.cohere.com/north/changelog
- https://private.docs.cohere.com/docs/deployment-overview

## Requirements

## Analysis

## Design Issues

## Plan
Plan is one or a combination of the following
- 3 x 128G 32core 13/14 gen intel systems for the 3 node k8s cluster (with RTX cards as required) - this would satisfy the 72 core count and 290G ram - but not the 140 x 3 = 420G vram requirement
- combination of local (128G DGX spark) and offsite models connected by remote API


# Requirements
- 4 sets of dev licenses
- NVAIE collocation
- Spark deployment - internal team docs
- OCP deployment focus
- OCP AI underlay below North
- NVAIE collocation with OCP AI and North - secondary eval only
- 384g cluster
- 256g cluster
- 128g sno cluster
- reduced GPU capability - API inference offlocading
- hugging face keys for cohere model cards
- replicated keys
- buganizer/jira/gitlab issue tracking
- tier 1 support
- partner liason
- private documentation flag allowlisting
- documentation extract for pinned release
- air-gapped chart/image bundles
- 

# Partner Email

## 1 - Dev/Staging Licenses/Keys
Registry credentials and a License ID for 3-4 dev deployments plus additional developers on the team (excluding production deployment)

## 2 - Deployments
### Deployment Sizing
https://private.docs.cohere.com/docs/compute-requirements#cpu-compute

#### GPU
The minimum requirements of a production deployment of North as of Dec 2026 is 2 x H100/A100s at 80G each = 160G VRAM.

There is mention of RTX-6000 (Blackwell?) capability early 2026 - support here would aide us for non-DC or professional GPU support 
The standard deployment is 3 GPU containers (North mini, "packed" compass and parse)

- North mini = 
- Packed compass (Embed and Rerank) = 1 H100/A100 = 80G vRAM
- Parse = 1 H100/A100 = 80G vRAM
- Note: vision parser needs its own H100/A100 per instance.

   
#### CPU
For CPU requirements: 72 vCPUs and 292G ram on a recommended 10 node (8-16vCPU/32-64G), min 1 node kubernetes cluster on ia64/amd64/x86-64 images, along with 1.5Tb (2 x 768) minimum model extraction space (https://private.docs.cohere.com/docs/storage-requirements#node-level-storage-for-container-images).



### Production Cluster
Single node Openstack (SNO) with Openstack AI under North 2.  Hardware supports the 72 vCPU, 160g ram and 292g vram (with full NVLink 4 support) requirements.  

### Dev Clusters
#### 3 node OCP cluster with 384G ram, 96 vCores and 104G vRAM across 4 GPUs
This cluster is on 3 128g/32vCore machines - one of which is running NV4 NVLink 3 to shadow the production system but with a subset of vRAM.
The cluster satisfies the ram and core count but not the vram requirement.

#### 10 node OCP cluster with 240G ram, 180 vCores and no GPUs
This cluster will exercise the cpu only - hybrid API to model deployment.
This cluster only satisfies the core count, not the ram and vram requirements.


### Minor: aarch64/arm64 support - for DGX Spark
This single node device can either exercise the Cohere ARM deployment or act as a test remote model API target.
North is focused on ia64/amd64 images but there has been mention of DGX Spark support in March 2026.  The arm64 support would help with dev testing via offloaded model API support or minimal north deployment on the 128G 20 core machine.
I would expect the internal team that is working out Grace Blackwell GB300 or DGX superpod Vera Rubin capabilities around the ARM based processors would have dev/testing support for the GB10 chip.
Can we connect with the team that is developing the DGX Spark GB10/GB300 capability.
https://cohere.com/blog/cohere-sovereign-ai-nvidia

March 2026
```
We will make these models, and an optimized version of our agentic North platform, available on NVIDIA DGX Spark, bringing a high-performance, locally run enterprise workstation to Spark owners and customers.
```


### Hybrid deployment Testing
Support for systems without full GPU VRAM capability would be good - such as external model hosting via the API connector - where the cluster is CPU only or mixed CPU/GPU.

### Production Install
Full H100, H200 level deployment 

### OCP deployment
We will be following the OCP deployment variant below as primary.
https://private.docs.cohere.com/docs/advanced/feature-enablement/sandbox-openshift

## 3 - Artifacts
#### Versioning 
We see North 2.1.3 as of 1st Dec 2026, can we be kept up to date on the release cadence for the next 6 months at a partner level so we can plan for updates as required depending on the feature flag list.

### replicated.app
### Hugging Face

## 4 - Support
A Buganizer, Jira or git reference would be helpful tracking existing or originated deployment/runtime issues with the framework.

### Private Documentation
Can we get allowlisted access to tabs/content specific to deployment partners on sites such as the following.

## Pending Requests Summary
- dev license IDs and registry credentials
- DGX spark capability via internal cohere team
- Discussion on the technical dev minimums on the 292G ram and 





# My Deployments
- https://github.com/ObrienlabsDev/nvidia/issues/5

