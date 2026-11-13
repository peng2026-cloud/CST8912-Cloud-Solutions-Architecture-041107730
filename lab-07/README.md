# CST8912 Lab 7 Report — Azure Monitor Alerts and Log Analytics

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-11-12 to 2026-11-13 |
| **Lab title** | Graded Lab Activity 7 – Azure Monitor, including Log Analytics |

**Changes from the handout:**

- **Region West US instead of Canada Central, and VM size Standard_D2s_v3.** The template only allows Standard_D2s_v5, D2s_v6 and D2s_v7, and all three have 0 vCPU quota on my Azure for Students subscription in every allowed region. The only 2-vCPU x64 size with quota is Standard_D2s_v3 in West US, so I loaded a copy of the template that adds Standard_D2s_v3 as the default size. Nothing else in the template changed.
- **The portal has changed since the handout was written.** VM Insights opens a Monitor Settings page instead of a Configure button, the Delete panel has no "Apply force delete" box, and Logs opens in a new agent mode. I followed the handout's steps on the new pages.

## Task 1: Use a template to provision an infrastructure

![01_edit_template.png](screenshots/01_edit_template.png)

*Figure 1. Deploy a custom template → Build your own template in the editor → Load file: the template with 16 parameters, 10 variables and 10 resources.*

![02_custom_deployment_basics.png](screenshots/02_custom_deployment_basics.png)

*Figure 2. Custom deployment: resource group CST8912 (new), region West US, username localadmin, VM size Standard_D2s_v3; all other fields at their defaults.*

![03_review_create.png](screenshots/03_review_create.png)

*Figure 3. Review + create: customized template, 10 resources.*

The first deployment failed because my password did not meet the Windows complexity rule. I used Redeploy with a stronger password; the resources that were already created were kept.

![04_deployment_complete.png](screenshots/04_deployment_complete.png)

*Figure 4. Your deployment is complete.*

![05_resource_group.png](screenshots/05_resource_group.png)

*Figure 5. Resource group CST8912: one virtual network (az104-vnet) and one virtual machine (az104-vm0), with the NIC, NSG, public IP, disk, storage account, Log Analytics workspace and data collection rule (Subscription ID covered).*

![06_vm_insights_get_started.png](screenshots/06_vm_insights_get_started.png)

*Figure 6. Monitor → Insights → Virtual Machines → Configure Insights.*

![07_monitor_settings_capabilities.png](screenshots/07_monitor_settings_capabilities.png)

*Figure 7. Monitor Settings for az104-vm0: default log-based metrics to workspace az104-law11 and data collection rule az104-dcr11.*

![08_monitor_settings_review.png](screenshots/08_monitor_settings_review.png)

*Figure 8. Review + enable: Enable is greyed out because the template had already connected the VM to the data collection rule. Heartbeat and InsightsMetrics data were already arriving in the workspace.*

## Task 2: Create an alert

![09_alert_scope_resource_group.png](screenshots/09_alert_scope_resource_group.png)

*Figure 9. Create an alert rule → Scope: resource group CST8912, so the rule applies to any VM in it.*

![10_alert_select_signal.png](screenshots/10_alert_select_signal.png)

*Figure 10. See all signals: Delete Virtual Machine (Virtual Machines), an Activity log signal.*

![11_alert_condition_logic.png](screenshots/11_alert_condition_logic.png)

*Figure 11. Alert logic: Event level and Status left at All selected.*

## Task 3: Configure action group notifications

![12_action_group_basics.png](screenshots/12_action_group_basics.png)

*Figure 12. Create action group → Basics: resource group CST8912, region Global, name Alert the operations team, display name AlertOpsTeam.*

![13_action_group_email.png](screenshots/13_action_group_email.png)

*Figure 13. Notification type Email/SMS message/Push/Voice: Email to my college address (covered).*

![14_action_group_notifications.png](screenshots/14_action_group_notifications.png)

*Figure 14. Notifications: VM was deleted, Email.*

![15_action_group_review.png](screenshots/15_action_group_review.png)

*Figure 15. Review + create for the action group.*

![16_alert_rule_details.png](screenshots/16_alert_rule_details.png)

*Figure 16. Details: alert rule name VM was deleted, description "A VM in your resource group was deleted".*

![17_alert_rule_review.png](screenshots/17_alert_rule_review.png)

*Figure 17. Review + create for the alert rule: scope CST8912, the delete condition, and the action group with 1 email.*

## Task 4: Trigger an alert and confirm it is working

![18_delete_vm_confirm.png](screenshots/18_delete_vm_confirm.png)

*Figure 18. Virtual machines → az104-vm0 → Delete, confirmed by typing delete.*

The first alert email, sent to my college address on 2026-11-12, never arrived, because Algonquin's Microsoft 365 (Outlook) was down that afternoon. On 2026-11-13 I changed the action group's email to a personal address, redeployed the VM from the same template, and deleted it again. The email below is from that second run.

![18b_alert_email.png](screenshots/18b_alert_email.png)

*Figure 19. Alert email from azure-noreply@microsoft.com: "Important notice: Azure Monitor alert VM was deleted was activated" for az104-vm0 (Resource ID, caller and properties covered).*

![19_activity_log_alert_activated.png](screenshots/19_activity_log_alert_activated.png)

*Figure 20. Activity log: "Activity Log Alert activated" after the VM was deleted (email addresses covered).*

![20_alerts_verbose_fired.png](screenshots/20_alerts_verbose_fired.png)

*Figure 21. Monitor → Alerts: three verbose alerts named VM was deleted, one for each delete event (Started, Accepted, Succeeded).*

![21_alert_details.png](screenshots/21_alert_details.png)

*Figure 22. Alert details: fired because of Microsoft.Compute/virtualMachines/delete on az104-vm0 (email address covered).*

## Task 5: Configure an alert processing rule

![22_apr_scope.png](screenshots/22_apr_scope.png)

*Figure 23. Alert processing rules → Create → Scope: resource group CST8912.*

![23_apr_rule_settings.png](screenshots/23_apr_rule_settings.png)

*Figure 24. Rule settings: Suppress notifications.*

![24_apr_scheduling.png](screenshots/24_apr_scheduling.png)

*Figure 25. Scheduling: at a specific time, from today 10:00 PM to tomorrow 7:00 AM, Eastern Time.*

![25_apr_details.png](screenshots/25_apr_details.png)

*Figure 26. Details: resource group CST8912, rule name Planned Maintenance, description "Suppress notifications during planned maintenance."*

![26_apr_review.png](screenshots/26_apr_review.png)

*Figure 27. Review + create for the alert processing rule.*

## Task 6: Use Azure Monitor log queries

![27_logs_scope_cst8912.png](screenshots/27_logs_scope_cst8912.png)

*Figure 28. Monitor → Logs (agent mode off, KQL mode): the query scope is resource group CST8912.*

![28_logs_count_heartbeats.png](screenshots/28_logs_count_heartbeats.png)

*Figure 29. Queries → Count heartbeats: the query uses the Heartbeat table and counts az104-vm0's heartbeats from when it was running.*

![29_insightsmetrics_results.png](screenshots/29_insightsmetrics_results.png)

*Figure 30. The InsightsMetrics query from the handout: average CPU utilization of az104-vm0 in 5-minute bins.*

![30_insightsmetrics_chart.png](screenshots/30_insightsmetrics_chart.png)

*Figure 31. The resulting time chart. CPU stays below 1% because the VM was idle.*

## Clean up

![31_resource_group_before_delete.png](screenshots/31_resource_group_before_delete.png)

*Figure 32. Before deletion: the 12 resources in CST8912, including the two OS disks left by the two VM deployments (Subscription ID covered).*

![32_delete_resource_group.png](screenshots/32_delete_resource_group.png)

*Figure 33. Deleting CST8912 removes all 12 resources, including the action group, the alert rule and the alert processing rule.*

![33_resource_groups_empty.png](screenshots/33_resource_groups_empty.png)

*Figure 34. After deletion: "No resource groups to display". I also deleted NetworkWatcherRG, which Azure created automatically with the virtual network.*
