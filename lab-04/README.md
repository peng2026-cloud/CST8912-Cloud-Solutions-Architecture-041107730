# CST8912 Lab 4 Report — Azure SQL Database and Azure Data Factory

| | |
|---|---|
| **Name** | Peng Wang |
| **Student number** | 041107730 |
| **Course** | CST8912 – Cloud Solution Architecture |
| **Section** | 013 |
| **Professor** | Ragini Madaan |
| **Lab instructor** | Dhaval Vasveliya |
| **Date** | 2026-10-08 |
| **Lab title** | Graded Lab Activity 4 – Azure SQL Database & Azure Data Factory |

**Name changes:** `db8912demo`, `demo8912` and `demodb8912` were already taken (these names are unique across all of Azure), so I added my initials: server `db8912demo-pw`, storage account `demo8912pw`, data factory `demodb8912pw`. The server admin login is `db8912_peng`.

## 1. Create Azure SQL Database

![01a_sql_basics.png](screenshots/01a_sql_basics.png)

*Figure 1. Basics: resource group CST8912-demo (new), database db8912, new server db8912demo-pw in Canada Central, no elastic pool.*

![01b_sql_networking.png](screenshots/01b_sql_networking.png)

*Figure 2. Networking: public endpoint; Yes to "Allow Azure services and resources to access this server" and to "Add current client IP address".*

![01c_sql_security.png](screenshots/01c_sql_security.png)

*Figure 3. Security: Microsoft Defender for SQL set to Not now.*

![01d_sql_additional.png](screenshots/01d_sql_additional.png)

*Figure 4. Additional settings: Use existing data = Sample, so AdventureWorksLT is created.*

![01e_sql_review.png](screenshots/01e_sql_review.png)

*Figure 5. Review + create: SQL authentication, admin login db8912_peng, Development workload (General Purpose – Serverless, Gen5, 1 vCore), locally-redundant backup storage (client IP covered).*

With the Production workload selected, the database was zone redundant and the portal greyed out locally-redundant backups ("Only Zone-redundant backup storage options are offered for database with zone redundancy enabled"). The Development workload is not zone redundant, so LRS could be chosen as the handout asks.

![02a_sql_db_overview.png](screenshots/02a_sql_db_overview.png)

*Figure 6. The deployed database db8912 is Online in Canada Central (Subscription ID covered).*

## 2. Query the Database

![02b_query1_product.png](screenshots/02b_query1_product.png)

*Figure 7. Query editor, signed in with SQL authentication. SalesLT → Tables lists the sample tables; the first query returns 295 products.*

The current Query editor groups tables by schema (db8912 → SalesLT → Tables) instead of the single Tables folder in the handout's picture.

![02c_query2_join.png](screenshots/02c_query2_join.png)

*Figure 8. The JOIN query adds each product's category name from SalesLT.ProductCategory (295 rows).*

## 3. Create Storage Account and Container

![03a_storage_basics.png](screenshots/03a_storage_basics.png)

*Figure 9. Basics: demo8912pw in CST8912-demo, Canada Central, Standard, LRS.*

![03b_storage_review.png](screenshots/03b_storage_review.png)

*Figure 10. Review + create: the advanced, networking, data protection and encryption settings are the defaults.*

The container `productdata8912` was then created with the default private access level. It appears with the copied file in Figure 21.

## 4. Create Azure Data Factory

![04a_adf_basics.png](screenshots/04a_adf_basics.png)

*Figure 11. Basics: demodb8912pw in CST8912-demo, Canada Central, V2.*

![04b_adf_review.png](screenshots/04b_adf_review.png)

*Figure 12. Review + create: Git configuration, networking and advanced settings left at their defaults.*

## 5. Copy Data from SQL Database to Blob Storage

![05a_copy_properties.png](screenshots/05a_copy_properties.png)

*Figure 13. Data Factory Studio → Ingest → Copy Data tool: built-in copy task, run once now.*

![05b_source_sql_connection.png](screenshots/05b_source_sql_connection.png)

*Figure 14. Source: new Azure SQL Database connection to db8912demo-pw / db8912 with SQL authentication. Test connection: Connection successful.*

![05c_source_preview.png](screenshots/05c_source_preview.png)

*Figure 15. Source table SalesLT.Product selected; Preview data shows its rows.*

![06a_dest_blob_connection.png](screenshots/06a_dest_blob_connection.png)

*Figure 16. Destination: new Azure Blob Storage connection to demo8912pw with account key. Test connection: Connection successful (Subscription ID covered).*

![06b_dest_folder_file.png](screenshots/06b_dest_folder_file.png)

*Figure 17. Folder path productdata8912/, file name product.*

![06c_file_format.png](screenshots/06c_file_format.png)

*Figure 18. File format: DelimitedText, comma column delimiter, default row delimiter, header added.*

![07a_copy_summary.png](screenshots/07a_copy_summary.png)

*Figure 19. Summary: Azure SQL Database → Azure Blob Storage, pipeline CopyPipeline_biy.*

![07b_deployment_complete.png](screenshots/07b_deployment_complete.png)

*Figure 20. Deployment complete: datasets and pipeline created, and the pipeline ran successfully.*

![07c_container_product_csv.png](screenshots/07c_container_product_csv.png)

*Figure 21. Container productdata8912 now holds the blob product (1.3 MiB).*

I downloaded the blob to check it: a header row plus 295 data rows, the same row count as the query in Figure 7.

## 6. Clean Up

![08a_rg_resources.png](screenshots/08a_rg_resources.png)

*Figure 22. Before deletion: the four resources created in this lab, all in Canada Central (Subscription ID covered).*

![08b_delete_rg_confirm.png](screenshots/08b_delete_rg_confirm.png)

*Figure 23. Deleting CST8912-demo removes five resources, including the server's system database master.*

![08c_resource_groups_empty.png](screenshots/08c_resource_groups_empty.png)

*Figure 24. After deletion: "No resource groups to display".*

## 7. Findings and Analysis

- **PaaS database:** Azure SQL Database needed no VM or SQL Server installation. I chose only the size and settings, and Azure runs the server, patching and backups.
- **Serverless compute:** the Development default (General Purpose – Serverless) bills per vCore-second and pauses after 1 hour without activity, which suits a short lab.
- **Firewall:** the server firewall blocks everything by default. The client IP rule let the Query editor connect, and "Allow Azure services" let Data Factory reach the database.
- **Data Factory:** the Copy Data tool generated two linked services (the connections), a source and a destination dataset, and one pipeline with a copy activity, then ran it once.
- **Result:** Data Factory moved the Product table from a relational database into a CSV file in Blob Storage without any code.
