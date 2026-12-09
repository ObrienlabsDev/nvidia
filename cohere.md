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
- 4 sets of devlicenses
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

## Deployment
- https://github.com/ObrienlabsDev/nvidia/issues/5

