# CST8912 Lab 8 Report — Tags, Azure Policy and Resource Locks

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-11-21 |
| **Lab title** | Graded Lab Activity #8 – Tags, Azure Policy and resource locks |

**Changes from the handout:**

- **The portal has changed since the handout was written.** The Assign policy wizard reaches Parameters with one Next instead of two, the managed identity setting has its own tab, the storage account wizard requires a Primary service, and a passed validation no longer shows a green banner. I followed the handout's steps on the new pages.
- **Task 2: the portal pre-filled the required tag.** On the storage account's Tags tab, the portal added Cost Center : 000 from the policy. I removed it so that the account had no tag, as the handout says.
- **Task 3: the managed identity is required.** The Modify effect needs an identity to edit tags, so the portal checked Create a Managed Identity and greyed it out.
- **Task 5: the lock was removed first.** rg-lock blocked the deletion of the policy assignment (Figure 31), so I deleted the lock before the other clean-up steps.
- **Task 5: the Role:Infra tag.** No earlier task creates this tag, so I added it to the storage account and then deleted it as step 4 says.
- **Task 5: the resource group was also deleted** at the end, so nothing from this lab is left in the subscription.

## Task 1: Assign tags via the Azure portal

![01_create_rg_basics.png](screenshots/01_create_rg_basics.png)

*Figure 1. Create a resource group → Basics: subscription Azure for Students, name CST8912, region Canada Central.*

![02_create_rg_tags.png](screenshots/02_create_rg_tags.png)

*Figure 2. Tags: Cost Center : 000 on the resource group.*

![03_rg_created.png](screenshots/03_rg_created.png)

*Figure 3. Review + Create, then Create: resource group created.*

![04_rg_overview_tags.png](screenshots/04_rg_overview_tags.png)

*Figure 4. CST8912 Overview: location Canada Central, tag Cost Center : 000 (Subscription ID covered).*

## Task 2: Enforce tagging via an Azure policy

![05_policy_definitions_search.png](screenshots/05_policy_definitions_search.png)

*Figure 5. Policy → Authoring → Definitions, search "require a tag".*

![06_policy_definition.png](screenshots/06_policy_definition.png)

*Figure 6. Screenshot of the policy definition: Require a tag and its value on resources, effect Deny, parameters tagName and tagValue.*

![07_assign_scope.png](screenshots/07_assign_scope.png)

*Figure 7. Assign policy → Scope: Azure for Students, resource group CST8912.*

![08_assign_basics.png](screenshots/08_assign_basics.png)

*Figure 8. Basics: assignment name Require Cost Center tag with Default value, the handout's description, policy enforcement Default (enforcement).*

![09_assign_parameters.png](screenshots/09_assign_parameters.png)

*Figure 9. Parameters: Tag Name Cost Center, Tag Value 000.*

![10_assign_remediation.png](screenshots/10_assign_remediation.png)

*Figure 10. Remediation: a Deny policy does not support remediation tasks; Create a Managed Identity was left unchecked.*

![11_assign_review.png](screenshots/11_assign_review.png)

*Figure 11. Review + create, then Create.*

![12_sa1_basics.png](screenshots/12_sa1_basics.png)

*Figure 12. Create a storage account → Basics: resource group CST8912, name cst8912notag041107; all other fields at their defaults.*

![13_sa1_validation_failed.png](screenshots/13_sa1_validation_failed.png)

*Figure 13. Review: Validation failed, with errors on the Tags step.*

![14_sa1_policy_error.png](screenshots/14_sa1_policy_error.png)

*Figure 14. Tags step: the assignment Require Cost Center tag with Default value blocks the account.*

The same request from Azure CLI returned the message the handout asks to verify:

```text
(RequestDisallowedByPolicy) Resource 'cst8912clinotag041107' was disallowed by policy.
Policy assignment: Require Cost Center tag with Default value
Policy definition: Require a tag and its value on resources, effect deny
```

## Task 3: Apply tagging via an Azure policy

![15_assignment_deleted.png](screenshots/15_assignment_deleted.png)

*Figure 15. Policy → Assignments: Require Cost Center tag with Default value deleted.*

![16_inherit_basics.png](screenshots/16_inherit_basics.png)

*Figure 16. Assign policy → Basics: scope CST8912, definition Inherit a tag from the resource group if missing, the handout's name and description.*

![17_inherit_parameters.png](screenshots/17_inherit_parameters.png)

*Figure 17. Parameters: Tag Name Cost Center.*

![18_inherit_remediation.png](screenshots/18_inherit_remediation.png)

*Figure 18. Screenshot of the policy remediation page: Create a remediation task checked, policy to remediate Inherit a tag from the resource group if missing.*

![19_inherit_identity.png](screenshots/19_inherit_identity.png)

*Figure 19. Managed identity: system assigned, Canada Central, with the Contributor role.*

![20_inherit_review.png](screenshots/20_inherit_review.png)

*Figure 20. Review + create, then Create.*

![21_sa2_basics.png](screenshots/21_sa2_basics.png)

*Figure 21. Create a storage account → Basics: resource group CST8912, name cst8912inherit041107.*

![22_sa2_validation_passed.png](screenshots/22_sa2_validation_passed.png)

*Figure 22. Review: validation passed and Create is enabled.*

![23_sa2_review_no_tags.png](screenshots/23_sa2_review_no_tags.png)

*Figure 23. The end of the review page: no Tags section, so no tag was added by hand.*

![24_sa2_deployment_complete.png](screenshots/24_sa2_deployment_complete.png)

*Figure 24. Deployment complete → Go to resource.*

![25_sa2_tags_inherited.png](screenshots/25_sa2_tags_inherited.png)

*Figure 25. Tags blade: Cost Center : 000 was assigned to the storage account automatically.*

## Task 4: Configure and test resource locks

![26_add_lock.png](screenshots/26_add_lock.png)

*Figure 26. CST8912 → Settings → Locks → Add: lock name rg-lock, lock type Delete.*

![27_lock_created.png](screenshots/27_lock_created.png)

*Figure 27. rg-lock, type Delete, scope CST8912.*

![28_delete_rg_confirm.png](screenshots/28_delete_rg_confirm.png)

*Figure 28. Delete resource group: the warning that the group and its resources will be permanently deleted (Subscription ID covered).*

![29_delete_denied.png](screenshots/29_delete_denied.png)

*Figure 29. Notification denying the deletion: "Resource group CST8912 has locks applied. Remove the locks before deleting." (Subscription ID covered).*

![30_rg_still_exists.png](screenshots/30_rg_still_exists.png)

*Figure 30. CST8912 and its storage account are still there (Subscription ID covered).*

## Task 5: Clean up the resources

![31_cleanup_assignment_blocked_by_lock.png](screenshots/31_cleanup_assignment_blocked_by_lock.png)

*Figure 31. The first try to delete the assignment failed because CST8912 was locked (subscription IDs covered).*

![32_cleanup_lock_deleted.png](screenshots/32_cleanup_lock_deleted.png)

*Figure 32. rg-lock deleted.*

![33_cleanup_assignment_deleted.png](screenshots/33_cleanup_assignment_deleted.png)

*Figure 33. Assignments: the Inherit assignment deleted (Subscription ID covered).*

![34_cleanup_storage_list.png](screenshots/34_cleanup_storage_list.png)

*Figure 34. Storage accounts: cst8912inherit041107 in CST8912.*

![35_cleanup_role_infra_added.png](screenshots/35_cleanup_role_infra_added.png)

*Figure 35. Tags: Role : Infra added so that step 4 has a tag to delete.*

![36_cleanup_role_infra_deleted.png](screenshots/36_cleanup_role_infra_deleted.png)

*Figure 36. Role : Infra deleted and applied.*

![37_cleanup_delete_storage_confirm.png](screenshots/37_cleanup_delete_storage_confirm.png)

*Figure 37. Overview → Delete, confirmed by typing the account name (Subscription ID covered).*

![38_cleanup_storage_deleted.png](screenshots/38_cleanup_storage_deleted.png)

*Figure 38. No storage accounts to display.*

![39_cleanup_rg_delete_confirm.png](screenshots/39_cleanup_rg_delete_confirm.png)

*Figure 39. Delete resource group CST8912, now empty.*

![40_cleanup_rg_deleted.png](screenshots/40_cleanup_rg_deleted.png)

*Figure 40. CST8912 is gone. NetworkWatcherRG (East US) was created earlier by Azure, not by this lab.*
