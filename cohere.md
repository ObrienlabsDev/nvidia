# Cohere North 2
## Documentation
Cohere North on a single DGX spark with 128G as it was an advertised option in https://cohere.com/blog/cohere-sovereign-ai-nvidia
- see
- https://github.com/ObrienlabsDev/cohere-air-gapped-llm/issues/2
- https://github.com/ObrienlabsDev/cohere-air-gapped-llm/blob/main/src/cohere.py
- 
Private docs
- https://private.docs.cohere.com/docs/get-started/north-user-guide
- https://private.docs.cohere.com/docs/admin/overview
- https://private.docs.cohere.com/docs/security
- https://private.docs.cohere.com/reference/overview
- https://private.docs.cohere.com/north/changelog
- https://private.docs.cohere.com/docs/deployment-overview

## Requirements

## Analysis
### North Architecture
- https://private.docs.cohere.com/docs/kubernetes-components#architecture
- 

## Design Issues

## Deployment Plans
Cohere recommends gitops - as in ArgoCD - where helm deployments are for local/pocs - we can use either.  https://private.docs.cohere.com/docs/deployment-model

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
see https://private.docs.cohere.com/docs/install/registry-authenticate
- A Partner evaluation replicated license per dev cluster
- helm.cohere.com (see helm login via --username --password)
 and oci://helm.cohere.com/north/stable/cohere-eno
- docker login via registry.cohere.com
- cosign support when verifying image signatures off github.com ( install https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 )
- we should not need the inference API key except for types of dev deployments with offloading.
Cover off "North application entitlement"


### replicated.com proxy requirements
Discuss any requirements on pulling image artifacts via replicated.com.  While we are not air-gapped we should cover off this - in particular licensing.
https://docs.replicated.com/vendor/licenses-about
see
https://docs.cohere.com/docs/single-container-on-private-clouds

proxy.replicated.com and proxy-auth.replicated.com
see https://docs.replicated.com/enterprise/installing-general-requirements#firewall-openings-for-online-installations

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
Single node Openstack (SNO) with Openstack AI under North 2.  Hardware supports the 72 vCPU, 292g vram and 160g vram (with full NVLink 4 support) requirements.  

### Dev Clusters
If there is any deployment artifacts or license particulars that favor/pin/label/require A100, H100, H200 GPUs - can we relax these for dev deployments.

#### 3 node OCP cluster with 384G ram, 96 vCores and 104G vRAM across 4 GPUs
This cluster is on 3 128g/32vCore machines with 1 RTX-A6000, 2 RTX-A4500, 1 RTX-A4000 - where the 4500s run NV4 NVLink 3 to shadow nvlink issues in the production system but with a subset of vRAM.  The production system is SNO not distributed yet.
The cluster satisfies the ram and core count but not the vram requirement and will be significantly shower across PCIx8 and 10gbps ethernet.

#### 10 node OCP cluster with 240G ram, 188 vCores and no GPUs
This cluster will exercise the cpu only - hybrid API to model deployment.
This cluster only satisfies the core count, not the ram and vram requirements.

#### SNO single node openshift - only for OCP SNO shadowing
Currently on a 128G single node with a minimal 16G RTX GPU for operator testing.
RHCOS OCP 4.22.18 https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_on_a_single_node/preparing-to-install-sno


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

#### NVAIE collocation
There may be a requirement to deploy NVAIE (NVIDIA AI Enterprise) beside the North + OCP AI framework.  This will be discussed but for now our focus is North on top of OCP AI.
- https://docs.nvidia.com/run-ai/self-hosted/documentation/installation-and-configuration/overview#kubernetes-and-openshift
- https://docs.nvidia.com/datacenter/cloud-native/openshift/latest/nvaie-with-ocp.html

#### Discuss DELL North reference architecture
Dell has published an RA for north - we should review this doc as a team and discuss whether we will be utilizing anything from it - in particular Dell specific deployment artifacts.
https://www.dell.com/en-us/infohub/articles/solution-guide-agentic-ai-in-the-enterprise-with-cohere-north

### Production Install
Full NVL H100, H200 level deployment 

### OCP deployment
We will be following the OCP deployment variant below as primary.
https://private.docs.cohere.com/docs/advanced/feature-enablement/sandbox-openshift

## 3 - Artifacts
#### Versioning 
We see North 2.1.3 as of 1st Dec 2026, can we be kept up to date on the release cadence for the next 6 months at a partner level so we can plan for updates as required depending on the feature flag list.
As of 9 Dec we are still on 2.1.3 https://private.docs.cohere.com/changelog
```
2.1.3
	•	Platform Version: v2.1.3 (previous: v2.1.2)
	•	North App Version: v0.408.6 (previous: v0.408.5)
	•	Compass Chart Version: v5.24.11 (previous: v5.24.11)
	•	Compass App Version: v0.108.5 (previous: v0.108.5)
```

### replicated.app

### Hugging Face
https://huggingface.co/CohereLabs

## 4 - Support
A Buganizer, Jira or git reference would be helpful tracking existing or originated deployment/runtime issues with the framework.

### Private Documentation
Can we get allowlisted access to tabs/content specific to deployment partners on sites such as the following.
https://private.docs.cohere.com/docs





# My Deployments
- https://github.com/ObrienlabsDev/nvidia/issues/5


## Pending Requests Summary
- dev license IDs and registry credentials - Partner NFR/Evaluation Replicated License and K8s Entitlement Secret as well as Registry pull access on proxy.replicated.com and runtime license secret entitlements for North v2.0.x (North app), Cohere Compass and embed, rerank optionally vision parser repos.
- Optionally Partner API/Model vault keys - for online model/api calls
- deployment methods for ArgoCD with Helm 4 as a backup.
- - DGX spark capability via internal cohere team
- Discussion on the technical dev minimums on the 292G ram, 72 vCores and 160g vram requirements towards the goal of shadowing/testing/preparing-for the production deployment.  Suggested lower model sizes and 3+3 k8s cluster configs (256g ram, 64 cores across 2 machines for worker nodes and 3 x 16g and 60 cores for control plane)
- Cohere landing zone/poc configurations specific to or generic from OCP (or does Cohere have an RI for Openshift and/or Openshift AI)
-  



# Pending
## 20261214
### P1: Licenses
### P2: Partner status mail
### P3: Cohere supplied deployment templates
### P4: Minimal/Reduced deployment config - below 290G version
### P5: DGX Spark North deployment
- March 2026 https://github.com/ObrienlabsDev/cohere-air-gapped-llm/issues/2
###
