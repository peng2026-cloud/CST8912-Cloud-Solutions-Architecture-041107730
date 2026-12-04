# CST8912 Lab 10 Report — Azure Logic Apps

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-12-04 |
| **Lab title** | Graded Lab Activity #10 – Azure Logic Apps |

**Changes from the handout:**

- **Subscription and region.** Azure SQL cannot be created on the Azure for Students subscription: its "Allowed resource deployment regions" policy permits five regions, and Azure SQL is restricted in all five, while Canada East, where it is available, is outside the policy (Figure 1). I therefore used my pay-as-you-go subscription, Azure subscription 1. Canada Central is restricted for Azure SQL there too, so the SQL server and database are in Canada East. Everything else (both Logic Apps, the storage account, the Log Analytics workspace) is in Canada Central, as the handout asks. All resources are in one resource group, CST8912-lab10.
- **Task 1: free offer and networking.** I applied the Azure SQL Database free offer (General Purpose serverless, cost 0). On Networking I chose a public endpoint with "Allow Azure services and resources to access this server" set to Yes, so that the Logic App's SQL connector can reach the server, and "Add current client IP address" set to Yes, so that the Query editor can run the handout's SQL.
- **Task 1: recipient.** The handout's 'youremail' is my Gmail address. The emails are sent from my college Office 365 account.
- **Task 1: Logic App disabled after the test.** The workflow never sets EmailSent, so every 3-minute run would send the same three emails again. After the first run delivered the three emails, I disabled the Logic App.
- **Task 2: folder name and expression.** The handout asks for a folder named yyyy-mm-dd (2026-12-04), but its List blobs expression, `concat('/', utcNow('yyyy/MM/dd'))`, looks for the path /2026/12/04, which does not exist and has no container name. I followed both steps as written, so List blobs fails with 404 NotFound and the "has failed" branch sends the alert, which is the missing-file case the task demonstrates.
- **Task 2: blob connection.** The List blobs (V2) connection uses Access Key authentication on cst8912lab10files. The storage account's Create page now requires a Primary service; I chose Azure Blob Storage and kept the other defaults.
- **Task 3: workspace.** I created the Log Analytics workspace lab10-law for the diagnostic setting; the Event Hub destination is optional and not used.

## Task 1: Query SQL Database & Send Alert Emails

![01_region_check_cli.png](screenshots/01_region_check_cli.png)

*Figure 1. Azure CLI check: the Azure for Students region policy, Azure SQL server provisioning per region on both subscriptions, and the resource providers.*

![02_create_server.png](screenshots/02_create_server.png)

*Figure 2. Create SQL Database Server: lab10sql-pw in Canada East, SQL authentication.*

![03_basics_top.png](screenshots/03_basics_top.png)

*Figure 3. Basics: Azure subscription 1, resource group CST8912-lab10, free offer applied.*

![04_basics_bottom.png](screenshots/04_basics_bottom.png)

*Figure 4. Basics: database db8912 on lab10sql-pw, General Purpose serverless.*

![05_networking.png](screenshots/05_networking.png)

*Figure 5. Networking: public endpoint; Allow Azure services and Add current client IP address set to Yes.*

![06_review.png](screenshots/06_review.png)

*Figure 6. Review + create.*

![07_deployment_complete.png](screenshots/07_deployment_complete.png)

*Figure 7. Your deployment is complete.*

![08_query_editor_login.png](screenshots/08_query_editor_login.png)

*Figure 8. db8912 → Query editor: SQL server authentication.*

![09_create_table.png](screenshots/09_create_table.png)

*Figure 9. CREATE TABLE [dbo].[Alerts] succeeded.*

![10_insert_rows.png](screenshots/10_insert_rows.png)

*Figure 10. The three INSERT statements (demoApp1, demoApp2, demoApp3) succeeded.*

![11_select_rows.png](screenshots/11_select_rows.png)

*Figure 11. SELECT * FROM dbo.Alerts: three rows with EmailSent False.*

![12_logicapp_plan.png](screenshots/12_logicapp_plan.png)

*Figure 12. Create Logic App: Consumption (Multi-tenant) plan.*

![13_logicapp_review.png](screenshots/13_logicapp_review.png)

*Figure 13. Review + create: lab10-sql-alerts in Canada Central (Subscription ID covered).*

![14_logicapp_deployed.png](screenshots/14_logicapp_deployed.png)

*Figure 14. The Logic App is deployed.*

![15_recurrence.png](screenshots/15_recurrence.png)

*Figure 15. Recurrence trigger: interval 3, frequency Minute.*

![16_sql_connection.png](screenshots/16_sql_connection.png)

*Figure 16. SQL Server connection for Get rows (V2).*

![17_get_rows.png](screenshots/17_get_rows.png)

*Figure 17. Get rows (V2): server and database from the connection settings, table Alerts.*

![18_for_each.png](screenshots/18_for_each.png)

*Figure 18. For each: "Select an output from previous steps" set to value from Get rows (V2).*

![19_outlook_connection.png](screenshots/19_outlook_connection.png)

*Figure 19. Send an email (V2) inside the loop: Office 365 Outlook connection, signed in as the user.*

![20_send_email.png](screenshots/20_send_email.png)

*Figure 20. Send an email (V2): To = ToAddress, Subject = MailSubject, Body = MailBody.*

![21_run_history.png](screenshots/21_run_history.png)

*Figure 21. Run history: one run Succeeded; status Disabled after the test (Subscription ID covered).*

![22_run_details.png](screenshots/22_run_details.png)

*Figure 22. Run details: For each ran 3 times; iteration 1 sent demoApp1 to the Gmail address (covered), status code 200.*

![23_gmail_received.png](screenshots/23_gmail_received.png)

*Figure 23. The three emails demoApp1, demoApp2 and demoApp3 received.*

## Task 2: Trigger Email When Daily Folder File Is Missing

![24_storage_review.png](screenshots/24_storage_review.png)

*Figure 24. Create a storage account: cst8912lab10files in Canada Central.*

![25_new_container.png](screenshots/25_new_container.png)

*Figure 25. New container dailyfiles.*

![26_container_folder.png](screenshots/26_container_folder.png)

*Figure 26. Folder 2026-12-04 inside dailyfiles (it holds datafile.csv).*

![27_daily_recurrence.png](screenshots/27_daily_recurrence.png)

*Figure 27. lab10-daily-file-check, Recurrence: every day at 18:00, Eastern Time.*

![28_blob_connection.png](screenshots/28_blob_connection.png)

*Figure 28. Azure Blob Storage connection with Access Key authentication (key hidden).*

![29_list_blobs_expression.png](screenshots/29_list_blobs_expression.png)

*Figure 29. List blobs (V2): Folder = concat('/', utcNow('yyyy/MM/dd')).*

![30_missing_alert_email.png](screenshots/30_missing_alert_email.png)

*Figure 30. Send an email (V2): Subject "Daily File Missing Alert", Body "The file for today's folder was not uploaded."*

![31_run_after_failed.png](screenshots/31_run_after_failed.png)

*Figure 31. Send an email (V2) → Settings → Run after: Lists blobs (V2) has failed.*

![32_daily_run_failed_branch.png](screenshots/32_daily_run_failed_branch.png)

*Figure 32. Run details: List blobs failed on /2026/12/04 with 404 NotFound, and the email step ran.*

![33_gmail_missing_alert.png](screenshots/33_gmail_missing_alert.png)

*Figure 33. The Daily File Missing Alert email received.*

## Task 3: Monitor Workflows Using Azure Monitor

Runs history with status, duration and the inputs and outputs of each step is shown in Figures 21, 22 and 32.

![34_diagnostic_setting.png](screenshots/34_diagnostic_setting.png)

*Figure 34. lab10-daily-file-check → Diagnostic settings: lab10-diag sends allLogs to the Log Analytics workspace lab10-law and to the storage account cst8912lab10files.*

![35_log_analytics_query.png](screenshots/35_log_analytics_query.png)

*Figure 35. lab10-law → Logs, KQL mode: the handout's AzureDiagnostics query.*

The query returned no rows. The diagnostic setting was saved at 18:55 UTC and three runs followed (18:56, 19:00 and 19:11 UTC, all Succeeded), but 90 minutes later neither the workspace nor the storage account had any records. Microsoft documents this delay: “After you create a diagnostic setting, data should start flowing to your selected destinations within 90 minutes” ([Microsoft, 2026, “Expected latency after creating a diagnostic setting” section, para. 1](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings#:~:text=data%20should%20start%20flowing%20to%20your%20selected%20destinations%20within%2090%20minutes)). The AzureDiagnostics table itself “is created only when the destinations receive the first log records” ([Microsoft, 2026, “Expected latency after creating a diagnostic setting” section, para. 1](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings#:~:text=The%20table%20is%20created%20only%20when%20the%20destinations%20receive%20the%20first%20log%20records)).

I then ran the workflow once more at 20:30 UTC. Its logs reached the storage account at 20:35 UTC, in the new container insights-logs-workflowruntime (Figure 37), which shows that the diagnostic setting works. They had not reached the workspace by 20:48 UTC, when I started the cleanup, so Figure 35 has no rows.

![36_diagnostic_latency_doc.png](screenshots/36_diagnostic_latency_doc.png)

*Figure 36. Microsoft Learn, Diagnostic settings in Azure Monitor: the expected latency of up to 90 minutes.*

![37_storage_log_container.png](screenshots/37_storage_log_container.png)

*Figure 37. cst8912lab10files → Containers: insights-logs-workflowruntime, created by the diagnostic setting for the 20:30 UTC run.*

## Task 4: Cleanup & Lab Report

![38_rg_delete_confirm.png](screenshots/38_rg_delete_confirm.png)

*Figure 38. Delete resource group CST8912-lab10: the 10 resources it removes (both Logic Apps, the SQL server and its databases, the storage account, the three Logic Apps connections and the Log Analytics workspace), confirmed by typing the name (Subscription ID covered).*

![39_rg_deleted.png](screenshots/39_rg_deleted.png)

*Figure 39. Notification "Deleted resource group CST8912-lab10"; the group shows 0 resources (Subscription ID covered).*

## References

Microsoft. (2026, March 31). *Diagnostic settings in Azure Monitor*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings
