The API Billing module for OBP can use any compliant Invoicing / Accounting solution. 

The [OBP Billing App](https://github.com/OpenBankProject/OBP-Billing/tree/develop) calls the following APIs to create invoices for OBP API usage. It can also limit or disable Consumers in case of non payement.

* [OBP Consumer APIs](https://apiexplorersandbox.openbankproject.com/?tags=#OBPv2_1_0-enableDisableConsumers) (enable / disable consumers)
* [OBP Rate Limiting APIs](https://apiexplorersandbox.openbankproject.com/?tags=#OBPv3_1_0-callsLimit) (set rate limits per consumer)
* OBP Rate Limiting functionality on all OBP APIs (Call counters)
* [OBP Metrics](https://apiexplorersandbox.openbankproject.com/?tags=#OBPv2_1_0-getMetrics) and [OBP Aggregate Metrics APIs](https://apiexplorersandbox.openbankproject.com/?tags=#OBPv3_0_0-getAggregateMetrics) (query Consumer usage of APIs)

* Third party Invoicing APIs e.g. [Invoice Ninja](https://www.invoiceninja.org/) and integrated payment solution.
 
![OBP Billing](https://user-images.githubusercontent.com/485218/74542852-ac946c00-4f44-11ea-9ac7-58a2b1453fa4.png)

## Generated data in InvoiceNinja
Generated Clients

![Generated Clients](https://user-images.githubusercontent.com/2577334/74892333-4ab08800-53c4-11ea-896e-4834030fdf2f.png)

Generated Invoices
![Generated Invoices](https://user-images.githubusercontent.com/2577334/74840222-93832500-5361-11ea-993d-a46d97a5371e.png)

One Invoice detail
![One Invoice detail](https://user-images.githubusercontent.com/2577334/74892355-54d28680-53c4-11ea-9804-d468f5e0f10c.png)

Invoice pdf
![Invoice pdf](https://user-images.githubusercontent.com/2577334/74892369-58660d80-53c4-11ea-91c5-17cb89f2db99.png)

