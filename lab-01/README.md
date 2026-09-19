# CST8912 Lab 1 Report — Provisioning and Managing an Azure Virtual Machine

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-09-18 |
| **Lab title** | Graded Lab Activity #1 – Provisioning and Managing an Azure Virtual Machine |

## 1. Configuration Summary

| Item | Value |
|------|-------|
| Subscription type | Azure for Students |
| Resource group | `CST8912-Lab1-041107730` |
| VM name | `cst8912-vm-pw` |
| Region | West US 2 (resource group: Canada Central) |
| Image | Ubuntu Server 24.04 LTS - x64 Gen2 |
| Size | Standard_B2ts_v2 (2 vCPUs, 1 GiB memory, burstable) |
| OS disk | 30 GiB, Premium SSD LRS, delete with VM |
| Virtual network / subnet | `vnet-westus2-1` / `snet-westus2-1` (new, proposed by the portal) |
| Public inbound ports | SSH (22) only |
| Authentication | SSH public key, user `azureuser`, key pair `cst8912-key-pw` (RSA, generated on the first attempt and reused from "stored in Azure") |
| Log Analytics workspace | `cst8912-law-pw`, Pay-as-you-go (Per GB 2018) |
| Monitoring | VM Insights with Azure Monitor Agent and the data collection rule `msvmi-westus2-cst8912-vm-pw` (log-based metrics, classic) |

## 2. Variations from the Lab Instructions

**Region and VM size: West US 2 and Standard_B2ts_v2, instead of Canada Central and Standard_B1s.**

Standard_B1s could not be selected. The portal message was: *"This size is currently unavailable in CanadaCentral for this subscription: NotAvailableForSubscription."* I checked the five regions my subscription policy allows with `az vm list-skus` and `az vm list-usage`:

| Region | Standard_B1s | Smallest x64 size I could deploy |
|--------|:------------:|----------------------------------|
| Canada Central | Blocked | None (only Arm64 sizes are offered) |
| East US | Blocked | None (only v6/v7 sizes, vCPU quota 0) |
| South Central US | Blocked | None (only v6/v7 sizes, vCPU quota 0) |
| West US | Blocked | Standard_D2s_v3, about $81/month |
| **West US 2** | Blocked | Standard_B2ats_v2 ($6.86/month) and **Standard_B2ts_v2** ($7.59/month), both 2 vCPUs, 1 GiB |

I first deployed the cheapest option, Standard_B2ats_v2 (AMD). That deployment failed with *"AllocationFailed: We do not have sufficient capacity for the requested VM size in this region."* I deleted the failed VM and its leftover disk, NIC, public IP, NSG, and virtual network, kept the SSH key, and redeployed with **Standard_B2ts_v2**, the Intel equivalent (same 2 vCPUs and 1 GiB, $0.0104/hour), which succeeded. B2ts_v2 is burstable like B1s, has the same 1 GiB of memory, supports Premium SSD, and fits the Bsv2 family quota (2 of 10 vCPUs). In West US 2 it is available only when no availability zone is selected, which matches the lab setting "No infrastructure redundancy required". The Log Analytics workspace is also in West US 2 to match the VM. The resource group stays in Canada Central, because it only stores metadata.

**Portal layout.** The VM menu item "Insights" now opens the new "Monitor" experience, which enables OpenTelemetry metrics and recommended alerts by default. To follow the lab, I cleared OpenTelemetry metrics and recommended alerts, selected "[Classic] Log-based metrics", and chose my own workspace `cst8912-law-pw`. This installed the Azure Monitor Agent and created the data collection rule `msvmi-westus2-cst8912-vm-pw`.

No other variations: the OS disk is Premium SSD LRS, the image is Ubuntu Server 24.04 LTS x64 Gen2, and only SSH (22) is open.

## 3. Evidence

Subscription IDs, the workspace ID, email addresses, and private IP addresses are redacted in the screenshots.

### Task 1 – Resource group

![01_resource_group.png](screenshots/01_resource_group.png)

*Figure 1. The dedicated resource group `CST8912-Lab1-041107730` in Canada Central under Azure for Students, empty right after creation.*

### Tasks 2–5 – VM configuration and deployment

![02a_vm_review_create_top.png](screenshots/02a_vm_review_create_top.png)

*Figure 2. Review + create: Standard B2ts_v2 at $0.0104/hour, with the portal warning that SSH is open to the internet (expected for this lab).*

![02b_vm_review_create_basics_disks.png](screenshots/02b_vm_review_create_basics_disks.png)

*Figure 3. Basics: West US 2, no infrastructure redundancy, Ubuntu Server 24.04 LTS, x64, SSH public key for `azureuser`, key pair `cst8912-key-pw`, inbound SSH (22) only, no Spot.*

![02c_vm_review_create_disks_network.png](screenshots/02c_vm_review_create_disks_network.png)

*Figure 4. Disks and networking: image-default OS disk on Premium_LRS deleted with the VM; new virtual network, subnet and public IP; no load balancer; public IP and NIC deleted with the VM.*

![03_vm_deployment_complete.png](screenshots/03_vm_deployment_complete.png)

*Figure 5. The VM deployment completed at 1:16 PM.*

![04_vm_overview_running.png](screenshots/04_vm_overview_running.png)

*Figure 6. VM Overview: Status Running, West US 2, Standard B2ts v2 (2 vCPUs, 1 GiB), Ubuntu 24.04, agent status Ready.*

### Task 6 – Stop, start, restart

![05_vm_stopped_deallocated.png](screenshots/05_vm_stopped_deallocated.png)

*Figure 7. After Stop: Status is Stopped (deallocated), so compute is released and no longer billed.*

![06_vm_started.png](screenshots/06_vm_started.png)

*Figure 8. After Start: Status is Running again, with the same public IP address.*

![07_vm_restarted_activity_log.png](screenshots/07_vm_restarted_activity_log.png)

*Figure 9. Activity log: Restart, Start, and Deallocate all Succeeded. The earlier Failed and Delete entries are the first B2ats_v2 attempt described in section 2.*

### Task 7 – Log Analytics workspace

![08a_law_deployment_complete.png](screenshots/08a_law_deployment_complete.png)

*Figure 10. The workspace deployment completed.*

![08b_law_overview.png](screenshots/08b_law_overview.png)

*Figure 11. Workspace `cst8912-law-pw`: Active, West US 2, Pay-as-you-go pricing tier.*

### Task 8 – VM Insights

![09a_vm_insights_review_enable.png](screenshots/09a_vm_insights_review_enable.png)

*Figure 12. Monitoring configuration before enabling: log-based metrics (classic), workspace `cst8912-law-pw`, new data collection rule `msvmi-westus2-cst8912-vm-pw`, no OpenTelemetry metrics, no alert rules.*

![09b_vm_insights_performance.png](screenshots/09b_vm_insights_performance.png)

*Figure 13. Insights > Performance with data: logical disk 28.98 GB at 9% used, CPU utilization averaging 0.88%, available memory averaging 307 MB.*

![09c_vm_insights_cpu_memory.png](screenshots/09c_vm_insights_cpu_memory.png)

*Figure 14. The same view scrolled down to the logical disk IOPS and throughput charts.*

### Task 9 – SSH and Linux commands

![10_ssh_commands.png](screenshots/10_ssh_commands.png)

*Figure 15. SSH session as `azureuser`: `uname -a` reports Linux/Ubuntu on x86_64, `df -h` shows disk usage, and `verification.txt` contains `CST8912 Lab 1`.*

![11_ssh_top.png](screenshots/11_ssh_top.png)

*Figure 16. `top`: 99.8% idle, 841.8 MiB of memory visible to the guest, no swap.*

![11b_ssh_file_persists_after_restart.png](screenshots/11b_ssh_file_persists_after_restart.png)

*Figure 17. After another restart (`uptime` = 1 min), the file is still present with its original timestamp and content.*

### Task 10 – Cleanup

![12a_resource_group_before_cleanup.png](screenshots/12a_resource_group_before_cleanup.png)

*Figure 18. Before deletion: the nine resources in the group, all created by this lab.*

![12b_cleanup_confirmed.png](screenshots/12b_cleanup_confirmed.png)

*Figure 19. After deletion: `CST8912-Lab1-041107730` no longer appears. `NetworkWatcherRG` was created automatically by Azure and is not part of the lab.*

## 4. How the Components Relate

The **resource group** `CST8912-Lab1-041107730` is the management boundary: every resource below lives in it, so deleting the group removes the whole lab in one operation.

**Compute and storage.** The **VM** is the compute resource: a size (Standard_B2ts_v2) that fixes the vCPU and memory, plus an image (Ubuntu 24.04) that is copied onto the **OS disk** at creation. The OS disk is a separate **managed disk** resource attached to the VM. It keeps its data when the VM is stopped (deallocated), which is why the VM boots back into the same system after Stop and Start, and why the disk keeps costing money while compute does not.

**Networking.** The VM does not connect to the network directly. It has one **network interface (NIC)**, and the NIC is placed in the subnet `snet-westus2-1` of the **virtual network** `vnet-westus2-1`, which gives it a private IP address from the subnet's range. The **public IP address** is its own resource associated with the NIC's IP configuration; it is what makes the VM reachable from the internet. The **network security group (NSG)** is attached to the NIC and filters traffic: its inbound rule allows TCP 22, and everything else from the internet is denied by the default rules. An SSH connection therefore travels: my laptop → public IP → NSG rule (allow 22) → NIC → VM, where the SSH key pair authenticates `azureuser`.

**Monitoring.** The **Log Analytics workspace** `cst8912-law-pw` is the data store for logs and performance data. Enabling VM Insights installs the **Azure Monitor Agent** on the VM as a VM extension; the agent runs inside the guest OS and collects performance counters. The **data collection rule (DCR)** is the configuration that links them: it is associated with the VM and tells the agent *what* to collect (the VM Insights performance counters) and *where* to send it (the workspace). VM Insights then reads the workspace to draw the performance charts.

**IaaS responsibilities.** Azure runs the physical hosts, storage, network fabric, and hypervisor. I was responsible for everything I configured above: the guest OS and its software, who can sign in (SSH key), which ports are open (NSG), what is monitored (agent, DCR, workspace), and cost and cleanup.

```
SSH client (my laptop)
   |
Public IP address      cst8912-vm-pw-ip
   |
Network security group cst8912-vm-pw-nsg   (inbound rule: allow TCP 22)
   |
Network interface      cst8912-vm-pw42     (in subnet snet-westus2-1 of VNet vnet-westus2-1)
   |
Virtual machine        cst8912-vm-pw       (Ubuntu 24.04, Standard_B2ts_v2)
   |                      |
   |                   OS disk             (managed disk, Premium SSD LRS)
   |
Azure Monitor Agent                        (VM extension, runs inside the guest OS)
   |   data collection rule msvmi-westus2-cst8912-vm-pw: what to collect, where to send it
Log Analytics workspace cst8912-law-pw
   |
VM Insights                                (Performance charts)
```

## 5. Reflection

- **Compute.** The thing that surprised me most was how fast everything is. Once I picked a size that actually had capacity, the VM was created in about 30 seconds, and I never had to think about hardware. Stop took 14 seconds, Start 15 seconds, and Restart 28 seconds. When I stopped the VM from the portal, the status said *Stopped (deallocated)*, which means Azure took the compute back and stopped charging for it. Right after Start, the portal complained that the VM agent was not ready, but that went away by itself in under a minute, once Ubuntu finished booting. I expected the public IP to change after Stop and Start, but it stayed the same, because the portal gave me a Standard public IP and those are static. Inside the VM, `top` showed the CPU 99.8% idle and about 842 MiB of memory (a bit less than the 1 GiB I paid for, since the kernel keeps some). A machine that sits idle most of the time is exactly what a burstable size is for.
- **Storage.** I did not expect the OS disk to show up as its own resource in the resource group, separate from the VM, but it does. `df -h` showed a 29 GiB root file system with only 6% used, which lines up with the 30 GiB default disk. I wanted to see for myself that the disk does not depend on the VM running, so after creating `verification.txt` I restarted the VM and logged in again. `uptime` said the system had been up for 1 minute, and my file was still there with the same timestamp and content. So the data really does live on the managed disk, not on the compute.
- **Networking.** I only asked for one VM, but I ended up with five networking pieces around it: a virtual network, a subnet, a NIC, a public IP, and an NSG. The only open port was 22. Having SSH open to the whole internet is fine for a one-hour lab, but I would not leave it like that on a real server. There I would limit it to my own IP, or use Azure Bastion or just-in-time access.
- **Monitoring.** Monitoring does not come for free with the VM. I had to create the workspace first and then turn on VM Insights, and that step installed the Azure Monitor Agent and created the data collection rule for me. It was also not instant: I enabled it around 13:45, the charts were still empty ten minutes later, and the data only showed up somewhere between 10 and 20 minutes in. When it did, it showed CPU around 0.9%, about 307 MB of available memory, and a 29 GB disk at 9% used. Those are basically the same numbers I saw with `top` and `df -h`, which tells me the agent is measuring from inside the guest OS and not from the host.
- **Cost control.** What kept this cheap was picking the smallest burstable size I could get (B2ts_v2), not adding a data disk, keeping the default monitoring settings, and doing the whole lab in one sitting. One thing I learned is that stopping a VM is not the same as cleaning up: a deallocated VM still pays for its disk and public IP. The VM ran for about an hour at $0.0104 per hour, so the compute cost me about one cent.
- **Cleanup.** Putting everything in one dedicated resource group paid off at the end, because cleanup was a single delete. Before I deleted it, I went through the list and counted nine resources, all of them from this lab. The delete started at 18:10 UTC and the group was gone a few minutes later; `az group exists` came back `false`. I also noticed a `NetworkWatcherRG` group that I never created. Azure makes it automatically when you create a virtual network, and it only holds the free Network Watcher, so I left it alone, since the lab says to delete only the Lab 1 group.
