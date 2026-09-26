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

This lab connects three virtual networks with VNet peering. Two VNets are in one region and one is in another, so the lab uses both same-region (local) and cross-region (global) peering. One Windows Server VM in each VNet is then used to test Remote Desktop (TCP 3389) between the VNets over private IP addresses only.

| Lab label | Region (portal name) | Policy name |
|---|---|---|
| Region A | West US 2 | westus2 |
| Region B | West US | westus |

My Azure for Students subscription's "Allowed resource deployment regions" policy allows westus2, westus, eastus, southcentralus and canadacentral, not the five regions listed in the handout. West US 2 and West US are the only two of these where my subscription can deploy an x64 VM size with at least 2 vCPUs and 4 GiB. In East US, South Central US and Canada Central, every such size is either not available to my subscription or has a vCPU quota of 0, as I found in Lab 1 with `az vm list-skus` and `az vm list-usage`. The resource group `CST8912-demo` is in Region A (West US 2).

## 2. Resource Table

**Virtual networks**

| VNet | Region | IPv4 address space | Subnet |
|---|---|---|---|
| cst8912-vnet0 | West US 2 (A) | 10.0.0.0/16 | default – 10.0.0.0/24 |
| cst8912-vnet1 | West US (B) | 10.1.0.0/16 | default – 10.1.0.0/24 |
| cst8912-vnet2 | West US (B) | 10.2.0.0/16 | default – 10.2.0.0/24 |

All three subnets kept the portal default *Private subnet* (no default outbound access). No Bastion, Firewall, DDoS protection or NAT gateway was added.

**Virtual machines**

| VM | Region | VNet / subnet | Private IP | Size | Public IP | NIC network security group |
|---|---|---|---|---|---|---|
| vm0 | West US 2 | cst8912-vnet0 / default | 10.0.0.4 | Standard_B2ls_v2 (2 vCPUs, 4 GiB) | Standard (address redacted) | vm0-nsg: RDP (TCP 3389) allowed only from my public IPv4 address (/32) |
| vm1 | West US | cst8912-vnet1 / default | 10.1.0.4 | Standard_D2s_v3 (2 vCPUs, 8 GiB) | None | vm1-nsg: default rules only |
| vm2 | West US | cst8912-vnet2 / default | 10.2.0.4 | Standard_D2s_v3 (2 vCPUs, 8 GiB) | None | vm2-nsg: default rules only |

All three VMs use Windows Server 2022 Datacenter – x64 Gen2 with Trusted launch and no infrastructure redundancy. Each has a 127 GiB Standard SSD (LRS) OS disk and a Basic NIC network security group. None uses Spot or Azure Hybrid Benefit, and all three share the same temporary local administrator account.

**Peering links**

| VNet | Link name | Remote VNet | Type |
|---|---|---|---|
| cst8912-vnet0 | cst8912-vnet0-to-cst8912-vnet1 | cst8912-vnet1 | Global (West US 2 ↔ West US) |
| cst8912-vnet0 | cst8912-vnet0-to-cst8912-vnet2 | cst8912-vnet2 | Global (West US 2 ↔ West US) |
| cst8912-vnet1 | cst8912-vnet1-to-cst8912-vnet0 | cst8912-vnet0 | Global (West US ↔ West US 2) |
| cst8912-vnet1 | cst8912-vnet1-to-cst8912-vnet2 | cst8912-vnet2 | Local (West US) |
| cst8912-vnet2 | cst8912-vnet2-to-cst8912-vnet0 | cst8912-vnet0 | Global (West US ↔ West US 2) |
| cst8912-vnet2 | cst8912-vnet2-to-cst8912-vnet1 | cst8912-vnet1 | Local (West US) |

All six links show Peering status *Connected* and Sync status *Fully synchronized* (Figures 2–4). On every link only "Allow access to the remote virtual network" is enabled. Forwarded traffic, gateway or route server forwarding, and remote gateways are all off.

## 3. Substitutions

**Regions.** As explained in section 1, the handout's example regions are not in my subscription's allowed list.

**VM size.** The handout asks for Standard_B2s. The Azure Compute SKU API reports it as `NotAvailableForSubscription` for my subscription in both West US 2 and West US. I therefore used the lowest-cost available size with at least 2 vCPUs and 4 GiB in each region. Prices are pay-as-you-go prices with the Windows license included; the portal's Review + create page showed the same hourly prices.

- **vm0 (West US 2): Standard_B2ls_v2**, 2 vCPUs, 4 GiB, $0.0508/hour. This is the Intel version of Standard_B2als_v2, the equivalent named in the handout ($0.0468/hour). I did not use the AMD size because an AMD B-series v2 size (Standard_B2ats_v2) failed with *AllocationFailed* (insufficient capacity) in West US 2 in two of my earlier labs. The Intel size has the same vCPUs and memory and costs $0.004/hour more. Both B-series v2 sizes are available in West US 2 only without an availability zone, which matches "No infrastructure redundancy required".
- **vm1 and vm2 (West US): Standard_D2s_v3**, 2 vCPUs, 8 GiB, $0.209/hour. No B-series size is available to my subscription in West US: B2s, B2s_v2, B2ls_v2 and B2als_v2 are all `NotAvailableForSubscription`. The only 2-vCPU x64 sizes with quota there are D2_v3, D2s_v3, E2_v3 and E2s_v3. D2_v3 and E2_v3 support only Generation 1 images, so they cannot run the required Windows Server 2022 x64 Gen2 image with Trusted launch. E2s_v3 costs $0.24/hour, which leaves D2s_v3 as the cheapest usable size. The DSv3 quota in West US is 4 vCPUs, exactly enough for vm1 and vm2.

**Image and protocol.** Windows Server 2022 deployed without problems, so the Ubuntu fallback was not needed.

## 4. Virtual Networks and Peering

![01_virtual_networks.png](screenshots/01_virtual_networks.png)

*Figure 1 (checkpoint 1). The three VNets in `CST8912-demo`: cst8912-vnet0 in West US 2, cst8912-vnet1 and cst8912-vnet2 in West US.*

![02a_peerings_vnet0.png](screenshots/02a_peerings_vnet0.png)

*Figure 2 (checkpoint 2). cst8912-vnet0 → Peerings: the links to vnet1 and vnet2 (both global) are Connected and Fully synchronized.*

![02b_peerings_vnet1.png](screenshots/02b_peerings_vnet1.png)

*Figure 3 (checkpoint 2). cst8912-vnet1 → Peerings: the link to vnet0 (global) and the link to vnet2 (local) are Connected and Fully synchronized.*

![02c_peerings_vnet2.png](screenshots/02c_peerings_vnet2.png)

*Figure 4 (checkpoint 2). cst8912-vnet2 → Peerings: the links to vnet0 (global) and vnet1 (local) are Connected and Fully synchronized.*

**Local and global peering.** Both types connect two VNets so that their resources communicate by private IP address over the Microsoft backbone, with no gateway and no public internet in between. vnet1 ↔ vnet2 is **local peering**, because both VNets are in West US. vnet0 ↔ vnet1 and vnet0 ↔ vnet2 are **global peering**, because they connect West US 2 with West US. The portal settings are the same for both types. The difference is that global peering carries traffic between regions, which adds distance and is billed at a higher per-GB rate. Each *Add peering* created two directional links, one on each VNet, so three VNet pairs gave six links. Peering is not transitive. vm1 and vm2 can reach each other only because vnet1 and vnet2 have their own peering, not because both are peered with vnet0.

**Why the address spaces must not overlap.** Peering adds a route to the remote VNet's address space in each VNet, so the peered VNets act like one network for private addressing. If two VNets both used, for example, 10.0.0.0/16, an address such as 10.0.0.4 could exist on both sides and a route could not tell them apart. For this reason Azure does not allow peering between overlapping address spaces. With 10.0.0.0/16, 10.1.0.0/16 and 10.2.0.0/16, every private IP address is unique across the three VNets.

## 5. Virtual Machines

![03_virtual_machines_running.png](screenshots/03_virtual_machines_running.png)

*Figure 5 (checkpoint 3). vm0 (West US 2, Standard_B2ls_v2), vm1 and vm2 (West US, Standard_D2s_v3), all Running. vm0's public IP address is covered; vm1 and vm2 have none.*

Before connecting, I changed the RDP inbound rule in vm0-nsg (priority 300) from source *Any* to my own public IPv4 address with /32. The Connect page's *Check access* then reported "Port 3389 is accessible from source IP(s)". vm1 and vm2 have no public IP address and no custom inbound rules, so they cannot be reached from the internet.

## 6. Connectivity Tests

I ran the handout's command with `hostname;` in front, so that each screenshot also shows the name of the source VM:

```powershell
hostname; Test-NetConnection -ComputerName "10.1.0.4" -Port 3389 -InformationLevel Detailed
```

![04a_vm0_to_vm1.png](screenshots/04a_vm0_to_vm1.png)

*Figure 6 (checkpoint 4). From vm0 (10.0.0.4) to vm1 at 10.1.0.4, port 3389: TcpTestSucceeded : True.*

![04b_vm0_to_vm2.png](screenshots/04b_vm0_to_vm2.png)

*Figure 7 (checkpoint 4). From vm0 (10.0.0.4) to vm2 at 10.2.0.4, port 3389: TcpTestSucceeded : True.*

![04c_vm1_to_vm2.png](screenshots/04c_vm1_to_vm2.png)

*Figure 8 (checkpoint 4). From vm1 (10.1.0.4) to vm2 at 10.2.0.4, port 3389, run inside the nested Remote Desktop session from vm0 to vm1: TcpTestSucceeded : True.*

| Test | Source → destination | Peering used | Result |
|---|---|---|---|
| vm0 → vm1 | 10.0.0.4 → 10.1.0.4:3389 | Global (West US 2 → West US) | TcpTestSucceeded : True |
| vm0 → vm2 | 10.0.0.4 → 10.2.0.4:3389 | Global (West US 2 → West US) | TcpTestSucceeded : True |
| vm1 → vm2 | 10.1.0.4 → 10.2.0.4:3389 | Local (West US) | TcpTestSucceeded : True |

**Interpretation.**

- *True* means the TCP handshake to port 3389 completed between the two private IP addresses. The route through the peering exists, and neither the destination's NSG nor the Windows Firewall on the destination VM blocked the connection.
- The traffic could only use the peering. vm1 and vm2 have no public IP address, and each destination is a private address in another VNet. `NetRoute (NextHop)` is 10.0.0.1 or 10.1.0.1, the default gateway that Azure reserves as the first host address of the source subnet. Azure's routing takes over there and sends the traffic to the peered VNet.
- vm1-nsg and vm2-nsg have no custom inbound rule. The connections were allowed by the default rule AllowVNetInBound (priority 65000), because the VirtualNetwork service tag includes the address spaces of directly peered VNets. DenyAllInbound (priority 65500) still blocks traffic from the internet.
- The Remote Desktop sign-in from vm0 to vm1 at 10.1.0.4 also worked. A full RDP session, not only the TCP port, therefore works across global peering.
- These tests prove only that TCP 3389 is reachable. They do not measure performance or test other ports and protocols.

**Troubleshooting.** All three tests passed on the first attempt, so no connectivity troubleshooting was needed. Before each *Create*, I compared the Review + create summary with the lab table, because the Create a virtual machine page (a new preview experience) proposed settings that did not match the lab: a new virtual network and subnet instead of the lab VNet and its `default` subnet, an availability zone, and a new public IP address. After deployment I confirmed with the Azure CLI that each NIC was in the correct subnet and had its own NSG (vm0-nsg, vm1-nsg, vm2-nsg).

## 7. Cleanup

I closed the nested vm1 session and the vm0 session, then reviewed `CST8912-demo`. It held 16 resources, all created for this lab: 3 VNets, 3 VMs, 3 OS disks, 3 network interfaces, 3 NSGs and 1 public IP address. I then deleted the resource group.

![05_resource_group_deleted.png](screenshots/05_resource_group_deleted.png)

*Figure 9 (checkpoint 5). After deletion, the Resource groups list is empty: `CST8912-demo` no longer exists, and `az group exists --name CST8912-demo` also returned `false`.*

Azure had also created `NetworkWatcherRG` automatically when I created the first virtual network. It held only the Network Watcher instances for West US 2 and West US, which existed only because of this lab, so I deleted it too. Azure creates it again automatically the next time a virtual network is created.

**Privacy.** The screenshots are cropped to remove the browser address bar, the account menu and email, and the subscription ID. vm0's public IP address is covered, and the Remote Desktop window title, which shows it, is cropped out. No passwords or keys appear. The private 10.x addresses remain because they are required evidence.
