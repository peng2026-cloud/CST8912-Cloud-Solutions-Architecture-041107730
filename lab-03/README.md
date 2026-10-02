# CST8912 Lab 3 Report — Azure Storage Account and SAS Tokens

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-10-02 |
| **Lab title** | Graded Lab Activity 3 – Azure Storage Account & SAS Tokens |

## 1. Create Storage Account

![01a_create_basics.png](screenshots/01a_create_basics.png)

*Figure 1. Basics tab: resource group CST8912-demo (new), Canada Central, Standard, Geo-redundant storage (GRS).*

![01b_create_review.png](screenshots/01b_create_review.png)

*Figure 2. Review + create: all other tabs (networking, data protection, security) kept at their defaults.*

**Name change:** `labtest8912` was already taken (storage account names are unique across all of Azure), so I used `labtest8912pw`.

## 2. Modify Redundancy and Access Tier

![02a_redundancy_lrs.png](screenshots/02a_redundancy_lrs.png)

*Figure 3. Data management → Redundancy changed from GRS to Locally redundant storage (LRS); the map now shows only the primary region.*

![02b_access_tier_cool.png](screenshots/02b_access_tier_cool.png)

*Figure 4. Settings → Configuration: Blob access tier (default) set to Cool and saved.*

## 3. Create Container and Upload Blob

![03a_container_created.png](screenshots/03a_container_created.png)

*Figure 5. Container labtestcontainer8912 created.*

![03b_blob_uploaded.png](screenshots/03b_blob_uploaded.png)

*Figure 6. addresses.csv (from the sample files link) uploaded into the folder sampletest8912.*

![03c_blob_tier_hot.png](screenshots/03c_blob_tier_hot.png)

*Figure 7. The blob's access tier is Hot, set under Advanced during upload, even though the account default is Cool.*

## 4. Test Private Access

![04a_blob_url.png](screenshots/04a_blob_url.png)

*Figure 8. Blob properties: the URL is copied.*

![04b_private_access_denied.png](screenshots/04b_private_access_denied.png)

*Figure 9. The plain blob URL in an incognito window returns `PublicAccessNotPermitted`.*

The handout expects "resource not found". New storage accounts have **Allow Blob anonymous access** disabled by default (Figure 2), so Azure rejects every anonymous request at the account level with this error instead. Either way, the file cannot be read without authorization.

## 5. Generate Shared Access Signature (SAS)

![05a_generate_sas_settings.png](screenshots/05a_generate_sas_settings.png)

*Figure 10. Generate SAS with the defaults: account key, Read permission, valid for about 8 hours, HTTPS only.*

![05b_sas_token_url.png](screenshots/05b_sas_token_url.png)

*Figure 11. The generated SAS token and Blob SAS URL (the signature is covered).*

![05c_sas_download_incognito.png](screenshots/05c_sas_download_incognito.png)

*Figure 12. The Blob SAS URL in the incognito window works: Chrome downloads the file as "addresses (1).csv".*

The browser downloads a CSV instead of displaying it. The downloaded file is byte-for-byte identical to the original (328 bytes).

## 6. Create Lifecycle Management Rule

Lifecycle management is set on the storage account (Data management → Lifecycle management), not on the container.

![06a_rule_details.png](screenshots/06a_rule_details.png)

*Figure 13. Rule myrule8912, scope "Limit blobs with filters", blob type and subtype at their defaults (Block blobs, Base blobs).*

![06b_rule_condition.png](screenshots/06b_rule_condition.png)

*Figure 14. If base blobs were last modified more than 15 days ago, then move to cool storage.*

![06c_rule_list.png](screenshots/06c_rule_list.png)

*Figure 15. myrule8912 is Enabled for block blobs.*

## 7. Clean Up

![07a_delete_rg_confirm.png](screenshots/07a_delete_rg_confirm.png)

*Figure 16. Deleting the CST8912-demo resource group, which contains only the storage account labtest8912pw (Subscription ID covered).*

![07b_resource_groups_empty.png](screenshots/07b_resource_groups_empty.png)

*Figure 17. After deletion: "No resource groups to display".*

## 8. Findings and Analysis

- **Redundancy:** GRS keeps three copies in Canada Central and three more in the paired region; LRS keeps only three copies in one datacenter. LRS is cheaper but does not survive a regional outage, and the change took effect immediately.
- **Access tiers:** the account's default tier (Cool) applies only to blobs uploaded without a tier. A tier set on a blob (Hot) overrides it.
- **Private by default:** without anonymous access, the blob URL alone gives no access (Figure 9).
- **SAS:** a SAS URL grants access to one blob, with only Read permission, until the expiry time, without sharing the account key (Figures 10–12).
- **Lifecycle rule:** the rule moves blobs that have not been modified for 15 days to the cheaper Cool tier automatically. Azure notes that a new rule can take up to 24 hours to start running.
