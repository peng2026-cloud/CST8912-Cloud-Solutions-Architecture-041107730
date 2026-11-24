# CST8912 Lab 9 Report — Azure SQL Database Security

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-11-24 |
| **Lab title** | Graded Lab Activity #9 – Security features of Azure SQL Database |

**Changes from the handout:**

- **Subscription and region.** The Azure for Students subscription has an "Allowed resource deployment regions" policy that permits only five regions, and Azure SQL refuses to create a server in all five of them (Figures 1 and 2). Canada East is open for Azure SQL, but the student policy does not include it, so no region works on that subscription. I therefore used my own pay-as-you-go subscription, Azure subscription 1, which has no region policy. Canada Central is blocked there too, so the server is in Canada East, the other Canadian region. The table below is the Azure CLI check of 2026-11-24 (Figure 2).

  | Region | Allowed by the Azure for Students policy | Azure SQL server on Azure for Students | Azure SQL server on Azure subscription 1 |
  |---|---|---|---|
  | Canada Central | Yes | Restricted | Restricted |
  | East US | Yes | Restricted | Restricted |
  | West US | Yes | Restricted | Restricted |
  | West US 2 | Yes | Restricted | Restricted |
  | South Central US | Yes | Restricted (subscription) | Available |
  | **Canada East** | **No** | Available, but blocked by the policy | **Available (used)** |
- **Names.** The handout names the resource group three ways; I used CST8912-demo. The server name db8912demo is already taken, so the server is db8912demo-pw. The admin login is db8912peng, and the password is the one in the handout.
- **Task 1: free offer.** I applied the Azure SQL Database free offer so that the lab costs nothing. With the offer applied, the portal hides "Want to use SQL elastic pool?" and "Workload environment" and sets Compute + storage to General Purpose serverless, 2 vCores. Backup storage redundancy is locally redundant, as the handout asks.
- **Method 1 only.** I used Method 1 (the portal); Method 2 is an alternative way to deploy the same database.
- **Task 2: Defender is enabled at the subscription level.** In the current portal, the server's Microsoft Defender for Cloud page opens the Defender for Cloud overview until a plan is on. I turned on the Databases plan with only Azure SQL Databases selected (Figures 11 and 12), and the server page then showed "Enabled at the subscription-level", as in the handout's step 2.
- **Task 4: storage account kind.** The audit storage account's Create new pane defaults to general purpose v1, which Azure no longer allows for new accounts (AccountKindNotSupported, Figure 21). I changed only Account kind to StorageV2 and kept the other defaults. The account is named audit8912pw.
- **Task 5: Defender plan turned off.** Besides deleting the resource group, I set the subscription's Azure SQL Databases plan back to Off so that it cannot bill after the trial.

## Task 1: Deploy an Azure SQL Database

![01_students_canada_central_blocked.png](screenshots/01_students_canada_central_blocked.png)

*Figure 1. Azure for Students, Canada Central: "Your subscription does not have access to create a server in the selected region."*

![02_region_check_cli.png](screenshots/02_region_check_cli.png)

*Figure 2. Azure CLI check of SQL server provisioning: for Azure for Students, SQL is restricted in all five regions its policy allows, and Canada East, where SQL is available, is outside that policy; Azure subscription 1 has no region policy, and Canada East is available there.*

![03_create_server.png](screenshots/03_create_server.png)

*Figure 3. Create SQL Database Server: db8912demo-pw in Canada East, SQL authentication, admin db8912peng.*

![04_basics_top.png](screenshots/04_basics_top.png)

*Figure 4. Basics: Azure subscription 1, new resource group CST8912-demo, free offer applied (estimated cost 0.00 USD).*

![05_basics_bottom.png](screenshots/05_basics_bottom.png)

*Figure 5. Basics: database db8912 on the new server, General Purpose serverless, locally-redundant backup storage.*

![06_networking.png](screenshots/06_networking.png)

*Figure 6. Networking: public endpoint; Allow Azure services and Add current client IP address both set to Yes.*

![07_security.png](screenshots/07_security.png)

*Figure 7. Security: Enable Microsoft Defender for SQL set to Not now.*

![08_additional_settings.png](screenshots/08_additional_settings.png)

*Figure 8. Additional settings: Use existing data set to Sample (AdventureWorksLT).*

![09_review_create.png](screenshots/09_review_create.png)

*Figure 9. Review + create, then Create.*

![10_deployment_complete.png](screenshots/10_deployment_complete.png)

*Figure 10. Your deployment is complete.*

## Task 2: Configure Advanced Data Protection

![11_defender_sql_on.png](screenshots/11_defender_sql_on.png)

*Figure 11. Defender plans → Databases → Select types: Azure SQL Databases On (30-day free trial); the other database types stay Off.*

![12_defender_plans_saved.png](screenshots/12_defender_plans_saved.png)

*Figure 12. Databases plan On (1/4 selected), saved.*

![13_server_defender_on.png](screenshots/13_server_defender_on.png)

*Figure 13. db8912demo-pw → Microsoft Defender for Cloud: Microsoft Defender for SQL On, "Enabled at the subscription-level"; Recommendations (0).*

![14_server_settings.png](screenshots/14_server_settings.png)

*Figure 14. Server settings (the handout's "configure"): pricing and the 30-day trial, Vulnerability Assessment settings and Advanced Threat Protection settings.*

![15_security_alerts.png](screenshots/15_security_alerts.png)

*Figure 15. Security Alerts (0).*

## Task 3: Configure Data Classification

![16_classification_overview_before.png](screenshots/16_classification_overview_before.png)

*Figure 16. db8912 → Data Discovery & Classification: "Found 15 columns with classification recommendations"; nothing classified yet.*

![17_classification_recommendations.png](screenshots/17_classification_recommendations.png)

*Figure 17. Classification tab: the 15 recommended columns with their information types and sensitivity labels.*

![18_classification_select_all.png](screenshots/18_classification_select_all.png)

*Figure 18. Select all, then Accept selected recommendations.*

![19_classification_overview_after.png](screenshots/19_classification_overview_after.png)

*Figure 19. After Save, the Overview tab shows 15 classified columns, 5 tables with sensitive data and 5 information types.*

## Task 4: Configure Auditing

![20_audit_storage_create.png](screenshots/20_audit_storage_create.png)

*Figure 20. Server → Auditing → Storage → Create new: audit8912pw with the default settings.*

![21_audit_storage_v1_failed.png](screenshots/21_audit_storage_v1_failed.png)

*Figure 21. The default account kind (general purpose v1) failed, so Account kind was changed to StorageV2.*

![22_server_auditing.png](screenshots/22_server_auditing.png)

*Figure 22. Server-level auditing: Enable Azure SQL Auditing on, Storage, Azure subscription 1, audit8912pw, Retention (Days) 5.*

![23_server_auditing_saved.png](screenshots/23_server_auditing_saved.png)

*Figure 23. Auditing settings saved.*

![24_database_auditing.png](screenshots/24_database_auditing.png)

*Figure 24. db8912 → Auditing (database level): "Server-level Auditing: Enabled".*

![25_query_login_failed.png](screenshots/25_query_login_failed.png)

*Figure 25. Query editor: a sign-in with a wrong password fails.*

![26_query_login_succeeded.png](screenshots/26_query_login_succeeded.png)

*Figure 26. Sign-in with the correct password succeeds.*

![27_query_result.png](screenshots/27_query_result.png)

*Figure 27. Query on SalesLT.Customer: Succeeded, 10 rows.*

![28_audit_records_server.png](screenshots/28_audit_records_server.png)

*Figure 28. View audit logs → Server audit: DATABASE AUTHENTICATION FAILED, then DATABASE AUTHENTICATION SUCCEEDED and BATCH COMPLETED for db8912peng.*

![29_audit_records_database.png](screenshots/29_audit_records_database.png)

*Figure 29. Database audit: no records, because only server-level auditing is enabled.*

## Task 5: Clean up resources created during this lab

![30_rg_before_delete.png](screenshots/30_rg_before_delete.png)

*Figure 30. CST8912-demo before clean-up: audit8912pw, db8912 and db8912demo-pw, all in Canada East (Subscription ID covered).*

![31_rg_delete_confirm.png](screenshots/31_rg_delete_confirm.png)

*Figure 31. Delete resource group: four resources (including the master database), confirmed by typing CST8912-demo (Subscription ID covered).*

![32_defender_sql_off.png](screenshots/32_defender_sql_off.png)

*Figure 32. Defender plans: Databases set back to Off (0/4 selected) and saved.*

![33_cleanup_notifications.png](screenshots/33_cleanup_notifications.png)

*Figure 33. Notifications: Deleted resource group CST8912-demo, and the Defender plan change saved.*
