# CST8912 Lab 6 Report — Azure Private Link with a Private Endpoint

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-10-21 |
| **Lab title** | Graded Lab Activity 6 – Create, configure and test a private endpoint |

**Changes from the handout:**

- **Region West US 2 instead of Canada Central.** My Azure for Students subscription offers no x64 VM size in Canada Central, and Windows Server 2022 needs x64. A VM must be in the same region as its virtual network, so all resources are in West US 2.
- **Size Standard_B2ls_v2 instead of B1.** B1-series sizes are not available to this subscription.
- **Storage account `storage18912peng` instead of `Storage1-8912`.** Storage account names allow only lowercase letters and numbers, and `storage18912` was already taken.
- **Virtual network `8912-vnet1`.** The handout names it `8912-vnet1` when it is created and `8912-vnet` in later steps; both refer to this network.

## 1. Create a Virtual Network and Bastion Host

![01_vnet_basics.png](screenshots/01_vnet_basics.png)

*Figure 1. Basics: resource group CST8912demo (new), name 8912-vnet1, region West US 2.*

![02_vnet_security_bastion.png](screenshots/02_vnet_security_bastion.png)

*Figure 2. Security: Azure Bastion enabled, host name Bastion8912, new public IP address public-ip.*

![03_vnet_edit_subnet.png](screenshots/03_vnet_edit_subnet.png)

*Figure 3. Edit subnet: the default subnet renamed Subnet-1-8912, 10.0.0.0/24 (256 addresses).*

![04_vnet_address_space.png](screenshots/04_vnet_address_space.png)

*Figure 4. Address space 10.0.0.0/16 with Subnet-1-8912 and the AzureBastionSubnet that Bastion added.*

![05_vnet_review.png](screenshots/05_vnet_review.png)

*Figure 5. Review + create: validation passed.*

## 2. Create a Storage Account

![06_storage_basics.png](screenshots/06_storage_basics.png)

*Figure 6. Basics: storage18912peng in CST8912demo, West US 2, Standard.*

![07_storage_review.png](screenshots/07_storage_review.png)

*Figure 7. Review + create: Standard performance, locally-redundant storage (LRS).*

## 3. Disable Public Access to the Storage Account

![08_storage_disable_public.png](screenshots/08_storage_disable_public.png)

*Figure 8. Networking → Public network access set to Disable.*

## 4. Create a Private Endpoint

![09_pe_basics.png](screenshots/09_pe_basics.png)

*Figure 9. Basics: Privateendpoint-8912 with network interface Privateendpoint-8912-nic, West US 2.*

![10_pe_resource.png](screenshots/10_pe_resource.png)

*Figure 10. Resource: Microsoft.Storage/storageAccounts, storage18912peng, target sub-resource blob.*

![11_pe_network_policy.png](screenshots/11_pe_network_policy.png)

*Figure 11. Edit subnet network policy: Enabled, which turns on both Network security groups and Route tables.*

![12_pe_virtual_network.png](screenshots/12_pe_virtual_network.png)

*Figure 12. Virtual Network: 8912-vnet1, Subnet-1-8912, network policy Enabled, IP address allocated dynamically.*

![13_pe_dns.png](screenshots/13_pe_dns.png)

*Figure 13. DNS left at the defaults: integrate with the new private DNS zone privatelink.blob.core.windows.net.*

![14_pe_review.png](screenshots/14_pe_review.png)

*Figure 14. Review + create: validation passed (Subscription ID covered).*

## 5. Create a Test Virtual Machine

![15_vm_basics.png](screenshots/15_vm_basics.png)

*Figure 15. Basics: 8912-VM1 in West US 2, no infrastructure redundancy, Standard security type, Windows Server 2022 Datacenter x64 Gen2, Standard_B2ls_v2.*

![16_vm_basics_ports.png](screenshots/16_vm_basics_ports.png)

*Figure 16. Username and password authentication; public inbound ports None.*

![17_vm_networking.png](screenshots/17_vm_networking.png)

*Figure 17. Networking: 8912-vnet1, Subnet-1-8912, no public IP, Advanced NSG with a new nsg-1.*

![18_vm_review.png](screenshots/18_vm_review.png)

*Figure 18. Review + create.*

## 6. Storage Access Key and Blob Container

I copied the key1 connection string from the storage account's Access keys page. It is not shown here because it grants full access to the account.

![19_new_container.png](screenshots/19_new_container.png)

*Figure 19. New container named container with Private (no anonymous access).*

![20_container_created.png](screenshots/20_container_created.png)

*Figure 20. The container is listed in the storage account.*

## 7. Test Connectivity to the Private Endpoint

![21_bastion_connect.png](screenshots/21_bastion_connect.png)

*Figure 21. 8912-VM1 → Bastion: connect with the VM username and password.*

![22_bastion_session.png](screenshots/22_bastion_session.png)

*Figure 22. The Bastion session opens the VM desktop in the browser.*

![23_nslookup_private_ip.png](screenshots/23_nslookup_private_ip.png)

*Figure 23. `nslookup storage18912peng.blob.core.windows.net` returns 10.0.0.4 through storage18912peng.privatelink.blob.core.windows.net.*

10.0.0.4 is a private address in Subnet-1-8912, so the VM reaches the storage account through the private endpoint, not its public endpoint.

The new portal creates subnets as private subnets (no default outbound access), so the VM at first could not download Storage Explorer. I turned on default outbound access for Subnet-1-8912 and restarted the VM.

![24_storage_explorer_installed.png](screenshots/24_storage_explorer_installed.png)

*Figure 24. Microsoft Azure Storage Explorer installed on 8912-VM1.*

![25_storage_explorer_connected.png](screenshots/25_storage_explorer_connected.png)

*Figure 25. Connected to storage18912peng with the connection string (key hidden).*

![26_blob_container_via_private_endpoint.png](screenshots/26_blob_container_via_private_endpoint.png)

*Figure 26. Blob Containers shows the container created earlier, even though public network access is disabled.*

## 8. Clean Up

![27_resource_group_before_delete.png](screenshots/27_resource_group_before_delete.png)

*Figure 27. Before deletion: the resources created in this lab (Subscription ID covered).*

![28_delete_resource_group.png](screenshots/28_delete_resource_group.png)

*Figure 28. Deleting CST8912demo removes 12 resources, including the private DNS zone's virtual network link.*

![29_resource_groups_empty.png](screenshots/29_resource_groups_empty.png)

*Figure 29. After deletion: "No resource groups to display". I also deleted NetworkWatcherRG, which Azure created automatically with the virtual network.*
