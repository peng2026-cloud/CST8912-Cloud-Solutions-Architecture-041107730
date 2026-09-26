# CST8912 Lab 2 Report — Local and Global VNet Peering

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-09-26 |
| **Lab title** | Graded Lab Activity 2 – Azure VNet Peering |

## 1. Purpose and Regions

The lab connects three VNets with local and global VNet peering, puts one Windows Server VM in each VNet, and tests Remote Desktop (TCP 3389) between the VMs over private IP addresses.

| Lab label | Region |
|---|---|
| Region A | West US 2 (westus2) |
| Region B | West US (westus) |

## 2. Resource Table

| VNet | Region | Address space | Subnet | VM | Private IP |
|---|---|---|---|---|---|
| cst8912-vnet0 | West US 2 (A) | 10.0.0.0/16 | default – 10.0.0.0/24 | vm0 | 10.0.0.4 |
| cst8912-vnet1 | West US (B) | 10.1.0.0/16 | default – 10.1.0.0/24 | vm1 | 10.1.0.4 |
| cst8912-vnet2 | West US (B) | 10.2.0.0/16 | default – 10.2.0.0/24 | vm2 | 10.2.0.4 |

## 3. Screenshot Checkpoints

**Checkpoint 1 – Virtual networks**

![01_virtual_networks.png](screenshots/01_virtual_networks.png)

*Figure 1. The three VNets and their regions.*

**Checkpoint 2 – Peerings**

![02a_peerings_vnet0.png](screenshots/02a_peerings_vnet0.png)

*Figure 2. cst8912-vnet0: links to vnet1 and vnet2, Connected and Fully synchronized.*

![02b_peerings_vnet1.png](screenshots/02b_peerings_vnet1.png)

*Figure 3. cst8912-vnet1: links to vnet0 and vnet2, Connected and Fully synchronized.*

![02c_peerings_vnet2.png](screenshots/02c_peerings_vnet2.png)

*Figure 4. cst8912-vnet2: links to vnet0 and vnet1, Connected and Fully synchronized.*

**Checkpoint 3 – Virtual machines**

![03_virtual_machines_running.png](screenshots/03_virtual_machines_running.png)

*Figure 5. vm0, vm1 and vm2 Running (vm0's public IP address is covered).*

**Checkpoint 4 – Test-NetConnection**

I added `hostname;` before the handout's command so that each screenshot shows the source VM name.

![04a_vm0_to_vm1.png](screenshots/04a_vm0_to_vm1.png)

*Figure 6. vm0 → vm1 (10.1.0.4), port 3389: TcpTestSucceeded : True.*

![04b_vm0_to_vm2.png](screenshots/04b_vm0_to_vm2.png)

*Figure 7. vm0 → vm2 (10.2.0.4), port 3389: TcpTestSucceeded : True.*

![04c_vm1_to_vm2.png](screenshots/04c_vm1_to_vm2.png)

*Figure 8. vm1 → vm2 (10.2.0.4), port 3389, run in the nested RDP session from vm0 to vm1: TcpTestSucceeded : True.*

**Checkpoint 5 – Cleanup**

![05_resource_group_deleted.png](screenshots/05_resource_group_deleted.png)

*Figure 9. After deletion, CST8912-demo is no longer listed.*

## 4. Local Peering, Global Peering and Address Spaces

- **Local peering** connects two VNets in the same region: vnet1 ↔ vnet2 (both in West US).
- **Global peering** connects two VNets in different regions: vnet0 ↔ vnet1 and vnet0 ↔ vnet2 (West US 2 ↔ West US).
- In both cases the VMs communicate by private IP address over the Microsoft backbone, without a gateway or the public internet.
- **The address spaces must not overlap** because peering adds a route to the remote VNet's address space. If two VNets used the same range, one IP address could exist in both, and Azure could not route to it, so Azure does not allow the peering.

## 5. Test-NetConnection Results

| Test | Peering | Result |
|---|---|---|
| vm0 → vm1 (10.1.0.4:3389) | Global | TcpTestSucceeded : True |
| vm0 → vm2 (10.2.0.4:3389) | Global | TcpTestSucceeded : True |
| vm1 → vm2 (10.2.0.4:3389) | Local | TcpTestSucceeded : True |

Each *True* means the source VM opened a TCP connection to port 3389 on the destination VM's private IP. The peering routes the traffic, and the destination NSG allows it through the default rule AllowVNetInBound, which covers peered VNets. vm1 and vm2 have no public IP address, so these connections could only use the peering. The test shows only that port 3389 is reachable; it does not test performance or other ports.

**Troubleshooting:** none was needed. All three tests passed on the first attempt.

## 6. Substitutions

| Item | Handout | Used | Reason |
|---|---|---|---|
| Regions | Example: Denmark East and Sweden Central | West US 2 and West US | The handout says: "From the allowed values available in your subscription, choose two different regions." Both are allowed by my subscription's policy and have VM sizes I can use. |
| vm0 size | Standard_B2s | Standard_B2ls_v2 (2 vCPUs, 4 GiB) | B2s is not available to my subscription. B2ls_v2 is the Intel version of the handout's alternative, B2als_v2, with the same 2 vCPUs and 4 GiB. |
| vm1 and vm2 size | Standard_B2s | Standard_D2s_v3 (2 vCPUs, 8 GiB) | West US has no B-series size for my subscription. D2s_v3 is the cheapest size there that runs Windows Server 2022 Gen2. |

## 7. Cleanup

After the tests I deleted the CST8912-demo resource group and all 16 resources in it. Figure 9 shows that it no longer exists.
