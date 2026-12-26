# NVIDIA CUDA Systems Engineering, Development, Devops
20261121

# Rack Servers
## Lenovo
## Dell
### iDRAC
- https://github.com/dell/iDRAC-Redfish-Scripting
- https://www.dell.com/support/kbdoc/en-ca/000176472/idrac-cmc-openmanage-enterprise-openmanage-integration-with-microsoft-windows-admin-center-openmanage-integration-with-servicenow-and-dpat-trial-licenses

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

### NFD (Node Function Discovery) and GPU Operator for OCP 4.22 on dual RTX-A4500 NVL4 cards


see 
https://github.com/ObrienlabsDev/nvidia/issues/9

<img width="1326" height="941" alt="Screenshot 2026-12-25 at 19 45 15" src="https://github.com/user-attachments/assets/ae53cbaf-ccac-4b60-8f89-f801964689ab" />

<img width="1368" height="616" alt="Screenshot 2026-12-25 at 19 00 06" src="https://github.com/user-attachments/assets/140bf229-fd15-492d-be74-713b1010d146" />

<img width="776" height="398" alt="Screenshot 2026-12-25 at 19 49 11" src="https://github.com/user-attachments/assets/303b07c5-3e20-487b-986a-fa8a619f053e" />

And the case temperature drops from 46c to 35c as expected as the GPU operator lowers the idle gpu frequency.

```
@mbp8 13900ksd % cat << EOF | oc create -f -

apiVersion: v1
kind: Pod
metadata:
  name: cuda-vectoradd
spec:
  restartPolicy: OnFailure
  containers:
  - name: cuda-vectoradd
    image: "nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda12.5.0-ubi8"
    resources:
      limits:
        nvidia.com/gpu: 1
EOF
pod/cuda-vectoradd created
@mbp8 13900ksd % oc logs cuda-vectoradd
[Vector addition of 50000 elements]
Copy input data from the host memory to the CUDA device
CUDA kernel launch with 196 blocks of 256 threads
Copy output data from the CUDA device to the host memory
Test PASSED
Done
@mbp8 13900ksd % oc project nvidia-gpu-operator
Now using project "nvidia-gpu-operator" on server "https://api.dual4500.obrienlabs.dev:6443".
@mbp8 13900ksd % oc get pod -owide -lopenshift.driver-toolkit=true
NAME                                           READY   STATUS    RESTARTS   AGE   IP            NODE                NOMINATED NODE   READINESS GATES
nvidia-driver-daemonset-9.8.20261006-0-8hqv5   2/2     Running   0          10m   10.128.0.70   40-ed-00-a2-eb-55   <none>           <none>
@mbp8 13900ksd % oc exec -it nvidia-driver-daemonset-9.8.20261006-0-8hqv5 -- nvidia-smi
Sat Dec 26 00:39:24 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.91.07              Driver Version: 595.91.07      CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA RTX A4500               On  |   00000000:01:00.0 Off |                  Off |
| 30%   43C    P8             24W /  200W |       1MiB /  20470MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA RTX A4500               On  |   00000000:02:00.0 Off |                  Off |
| 30%   41C    P8             24W /  200W |       1MiB /  20470MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
@mbp8 13900ksd % oc get nodes -o json |                                                
jq '.items[] | {
  node: .metadata.name,
  nvidiaPCI: .metadata.labels["feature.node.kubernetes.io/pci-10de.present"],
  gpuCapacity: .status.capacity["nvidia.com/gpu"],
  gpuAllocatable: .status.allocatable["nvidia.com/gpu"]
}'
{
  "node": "40-ed-00-a2-eb-55",
  "nvidiaPCI": "true",
  "gpuCapacity": "2",
  "gpuAllocatable": "2"
}
@mbp8 13900ksd % oc get nodes -o wide                                                  
NAME                STATUS   ROLES                         AGE     VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                                                KERNEL-VERSION                 CONTAINER-RUNTIME
40-ed-00-a2-eb-55   Ready    control-plane,master,worker   4d22h   v1.35.8   192.168.0.173   <none>        Red Hat Enterprise Linux CoreOS 9.8.20261006-0 (Plow)   5.14.0-687.55.1.el9_8.x86_64   cri-o://1.35.9-12.rhaos4.22.git4c168db.el9

```


### NVLINK bandwidth testing
- NVLink - https://github.com/ObrienlabsDev/blog/issues/234 via https://github.com/NVIDIA/nvbandwidth
```
ubuntu@13900ksd:~$ lspci -nn
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
ip -br link
nvidia-smi -L
nvidia-smi topo -m
nvidia-smi nvlink --status
0000:00:00.0 Host bridge [0600]: Intel Corporation Device [8086:a700] (rev 01)
0000:00:01.0 PCI bridge [0604]: Intel Corporation Device [8086:a70d] (rev 01)
0000:00:01.1 PCI bridge [0604]: Intel Corporation Device [8086:a72d] (rev 01)
0000:00:02.0 VGA compatible controller [0300]: Intel Corporation Raptor Lake-S GT1 [UHD Graphics 770] [8086:a780] (rev 04)
0000:00:06.0 System peripheral [0880]: Intel Corporation RST VMD Managed Controller [8086:09ab]
0000:00:0a.0 Signal processing controller [1180]: Intel Corporation Raptor Lake Crashlog and Telemetry [8086:a77d] (rev 01)
0000:00:0e.0 RAID bus controller [0104]: Intel Corporation Volume Management Device NVMe RAID Controller Intel Corporation [8086:a77f]
0000:00:14.0 USB controller [0c03]: Intel Corporation Raptor Lake USB 3.2 Gen 2x2 (20 Gb/s) XHCI Host Controller [8086:7a60] (rev 11)
0000:00:14.2 RAM memory [0500]: Intel Corporation Raptor Lake-S PCH Shared SRAM [8086:7a27] (rev 11)
0000:00:14.3 Network controller [0280]: Intel Corporation Raptor Lake-S PCH CNVi WiFi [8086:7a70] (rev 11)
0000:00:15.0 Serial bus controller [0c80]: Intel Corporation Raptor Lake Serial IO I2C Host Controller #0 [8086:7a4c] (rev 11)
0000:00:15.1 Serial bus controller [0c80]: Intel Corporation Raptor Lake Serial IO I2C Host Controller #1 [8086:7a4d] (rev 11)
0000:00:15.2 Serial bus controller [0c80]: Intel Corporation Raptor Lake Serial IO I2C Host Controller #2 [8086:7a4e] (rev 11)
0000:00:16.0 Communication controller [0780]: Intel Corporation Raptor Lake CSME HECI #1 [8086:7a68] (rev 11)
0000:00:17.0 System peripheral [0880]: Intel Corporation RST VMD Managed Controller [8086:09ab]
0000:00:1a.0 PCI bridge [0604]: Intel Corporation Raptor Lake PCI Express Root Port #25 [8086:7a48] (rev 11)
0000:00:1b.0 PCI bridge [0604]: Intel Corporation Raptor Lake PCI Express Root Port #17 [8086:7a40] (rev 11)
0000:00:1b.4 PCI bridge [0604]: Intel Corporation Raptor Lake PCI Express Root Port #21 [8086:7a44] (rev 11)
0000:00:1c.0 PCI bridge [0604]: Intel Corporation Raptor Lake PCI Express Root Port #1 [8086:7a38] (rev 11)
0000:00:1c.1 PCI bridge [0604]: Intel Corporation Device [8086:7a39] (rev 11)
0000:00:1c.3 PCI bridge [0604]: Intel Corporation Raptor Lake PCI Express Root Port #4 [8086:7a3b] (rev 11)
0000:00:1c.4 PCI bridge [0604]: Intel Corporation Device [8086:7a3c] (rev 11)
0000:00:1d.0 System peripheral [0880]: Intel Corporation RST VMD Managed Controller [8086:09ab]
0000:00:1f.0 ISA bridge [0601]: Intel Corporation Raptor Lake LPC/eSPI Controller [8086:7a04] (rev 11)
0000:00:1f.3 Audio device [0403]: Intel Corporation Raptor Lake High Definition Audio Controller [8086:7a50] (rev 11)
0000:00:1f.4 SMBus [0c05]: Intel Corporation Raptor Lake-S PCH SMBus Controller [8086:7a23] (rev 11)
0000:00:1f.5 Serial bus controller [0c80]: Intel Corporation Raptor Lake SPI (flash) Controller [8086:7a24] (rev 11)
0000:01:00.0 VGA compatible controller [0300]: NVIDIA Corporation GA102GL [RTX A4500] [10de:2232] (rev a1)
0000:01:00.1 Audio device [0403]: NVIDIA Corporation GA102 High Definition Audio Controller [10de:1aef] (rev a1)
0000:02:00.0 VGA compatible controller [0300]: NVIDIA Corporation GA102GL [RTX A4500] [10de:2232] (rev a1)
0000:02:00.1 Audio device [0403]: NVIDIA Corporation GA102 High Definition Audio Controller [10de:1aef] (rev a1)
0000:05:00.0 Ethernet controller [0200]: Aquantia Corp. AQtion AQC107 NBase-T/IEEE 802.3an Ethernet Controller [Atlantic 10G] [1d6a:07b1] (rev 02)
0000:07:00.0 SATA controller [0106]: ASMedia Technology Inc. ASM1061/ASM1062 Serial ATA Controller [1b21:0612] (rev 02)
0000:08:00.0 Ethernet controller [0200]: Intel Corporation Ethernet Controller I226-V [8086:125c] (rev 06)
0000:09:00.0 PCI bridge [0604]: Intel Corporation Thunderbolt 4 Bridge [Maple Ridge 4C 2020] [8086:1136] (rev 02)
0000:0a:00.0 PCI bridge [0604]: Intel Corporation Thunderbolt 4 Bridge [Maple Ridge 4C 2020] [8086:1136] (rev 02)
0000:0a:01.0 PCI bridge [0604]: Intel Corporation Thunderbolt 4 Bridge [Maple Ridge 4C 2020] [8086:1136] (rev 02)
0000:0a:02.0 PCI bridge [0604]: Intel Corporation Thunderbolt 4 Bridge [Maple Ridge 4C 2020] [8086:1136] (rev 02)
0000:0a:03.0 PCI bridge [0604]: Intel Corporation Thunderbolt 4 Bridge [Maple Ridge 4C 2020] [8086:1136] (rev 02)
0000:0b:00.0 USB controller [0c03]: Intel Corporation Thunderbolt 4 NHI [Maple Ridge 4C 2020] [8086:1137]
0000:3f:00.0 USB controller [0c03]: Intel Corporation Thunderbolt 4 USB Controller [Maple Ridge 4C 2020] [8086:1138]
10000:e0:06.0 PCI bridge [0604]: Intel Corporation Raptor Lake PCIe 4.0 Graphics Port [8086:a74d] (rev 01)
10000:e0:17.0 SATA controller [0106]: Intel Corporation Raptor Lake SATA AHCI Controller [8086:7a62] (rev 11)
10000:e0:1d.0 PCI bridge [0604]: Intel Corporation Raptor Lake PCI Express Root Port #9 [8086:7a30] (rev 11)
10000:e0:1d.4 PCI bridge [0604]: Intel Corporation Device [8086:7a34] (rev 11)
10000:e1:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller S4LV008[Pascal] [144d:a80c]
10000:e2:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller S4LV008[Pascal] [144d:a80c]
10000:e3:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller S4LV008[Pascal] [144d:a80c]
NAME                           SIZE MODEL                                 SERIAL          FSTYPE          MOUNTPOINTS
loop0                            4K                                                       squashfs        /snap/bare/5
loop1                         66.8M                                                       squashfs        /snap/core24/2124
loop2                         12.7M                                                       squashfs        /snap/firmware-updater/262
loop3                         91.7M                                                       squashfs        /snap/gtk-common-themes/1535
loop4                         12.8M                                                       squashfs        /snap/firmware-updater/293
loop5                        287.3M                                                       squashfs        /snap/firefox/9322
loop6                         66.8M                                                       squashfs        /snap/core24/2307
loop7                        286.4M                                                       squashfs        /snap/firefox/9269
loop8                         50.3M                                                       squashfs        /snap/snapd/27738
loop9                        614.5M                                                       squashfs        /snap/gnome-46-2404/164
loop10                        11.9M                                                       squashfs        /snap/snap-store/1522
loop11                        11.9M                                                       squashfs        /snap/snap-store/1509
loop12                         402M                                                       squashfs        /snap/mesa-2404/1839
loop13                        32.5M                                                       squashfs        /snap/snapd/28332
loop14                         828K                                                       squashfs        /snap/snapd-desktop-integration/391
sda                           10.9T ST12000NT001-3LX101                   ZR807GTB
├─sda1                          16M
└─sda2                        10.9T                                                       ntfs
sdb                           14.6T ST16000NT001-3LV101                   ZRS07DQY        isw_raid_member
sdc                           14.6T ST16000NT001-3LV101                   ZRS09QQF        isw_raid_member
├─sdc1                          16M
└─sdc2                        14.6T
sdd                          465.8G Samsung SSD 870 EVO 500GB             S6PXNM0W713400W isw_raid_member
sde                          465.8G Samsung SSD 870 EVO 500GB             S6PXNZ0W811072N isw_raid_member
├─sde1                          16M
└─sde2                       465.7G
nvme0n1                        1.8T Samsung SSD 990 PRO with Heatsink 2TB S73HNJ0W920965W
├─nvme0n1p1                    100M                                                       vfat
├─nvme0n1p2                     16M
├─nvme0n1p3                    1.6T                                                       ntfs
└─nvme0n1p4                    711M                                                       ntfs
nvme1n1                      931.5G Samsung SSD 990 PRO 1TB               S73VNJ0W909406Z
├─nvme1n1p1                      1G                                                       vfat
├─nvme1n1p2                      2G                                                       ext4
└─nvme1n1p3                  928.5G                                                       LVM2_member
  └─ubuntu--vg-ubuntu--lv    928.5G                                                       ext4
nvme2n1                      931.5G Samsung SSD 990 PRO 1TB               S73VNJ0W909403V
├─nvme2n1p1                      1G                                                       vfat            /boot/efi
├─nvme2n1p2                      2G                                                       ext4            /boot
└─nvme2n1p3                  928.5G                                                       LVM2_member
  └─ubuntu--vg--1-ubuntu--lv 928.5G                                                       ext4            /
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eno2             DOWN           c8:7f:54:ce:24:e6 <NO-CARRIER,BROADCAST,MULTICAST,UP>
enp5s0           UP             40:ed:00:a2:eb:55 <BROADCAST,MULTICAST,UP,LOWER_UP>
wlp0s20f3        DOWN           70:1a:b8:34:93:d8 <NO-CARRIER,BROADCAST,MULTICAST,UP>
docker0          DOWN           c6:e5:9a:f2:ab:9c <NO-CARRIER,BROADCAST,MULTICAST,UP>
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
        GPU0    GPU1    CPU Affinity    NUMA Affinity   GPU NUMA ID
GPU0     X      NV4     0-31    0               N/A
GPU1    NV4      X      0-31    0               N/A

Legend:

  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
         Link 0: 14.062 GB/s
         Link 1: 14.062 GB/s
         Link 2: 14.062 GB/s
         Link 3: 14.062 GB/s
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
         Link 0: 14.062 GB/s
         Link 1: 14.062 GB/s
         Link 2: 14.062 GB/s
         Link 3: 14.062 GB/s

```


# Projects
- [OpenShell](openshell.md)
