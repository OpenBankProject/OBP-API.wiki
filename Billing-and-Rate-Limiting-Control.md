API Billing in OBP can be acheived with a combination of: 

* [OBP Consumer APIs](https://apiexplorersandbox.openbankproject.com/?tags=#OBPv2_1_0-enableDisableConsumers) (enable / disable consumers)
* [OBP Rate Limiting APIs](https://apiexplorersandbox.openbankproject.com/?tags=#OBPv3_1_0-callsLimit) (set rate limits per consumer)
* OBP Rate Limiting functionality on all OBP APIs (Call counters)
* OBP Metrics and Aggregate Metrics APIs (query Consumer usage of APIs)
* [OBP Billing App (which calls above APIs and below Invoice solution)](https://github.com/OpenBankProject/OBP-Billing/tree/develop)
* External Invoicing / Payment solution. e.g. [Invoice Ninja](https://www.invoiceninja.org/)
 
![OBP Billing](https://user-images.githubusercontent.com/485218/74542852-ac946c00-4f44-11ea-9ac7-58a2b1453fa4.png)