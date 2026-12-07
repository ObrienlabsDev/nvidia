# NVIDIA CUDA Systems Engineering, Development, Devops
20261121

# NVIDIA Equipment Inventory
see larger devices.csv at https://github.com/GoogleDistributedCloud/GDCBareMetal/blob/main/src/bmctl/devices.csv

- 128G (96G vram) GB10 DGX-Spark via DGX ubuntu 24
- 20G+20G dual NVLink 3.0 RTX-A4500 - ubuntu 24 on 13900KS 128G
- 48G RTX-A6000 - ubuntu 24 on 14900K 128G
- 24G+24G dual RTX-4090 via VM on 13900K 192G
- 16G RTX-A4000 and 4G RTX-A400 via VM on 13900K 128G
- 12G RTX-3500 Ada - via VM on Lenovo P1Gen6 laptop 13800H 96G
- 8G RTX-A1000 - ubuntu 24 on Lenovo SR250v3 32G
- 16G RTX-5000 - RHCOS (Turing gen)
- 4G RTX-P1000 - ubuntu 24 8700H 64G (Pascal gen - too old) 

## NVIDIA Validation
### NVLINK bandwidth testing
- NVLink - https://github.com/ObrienlabsDev/blog/issues/234 via https://github.com/NVIDIA/nvbandwidth

# Projects
- [OpenShell](openshell.md)
