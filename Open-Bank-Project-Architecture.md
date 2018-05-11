### Architecture Overview

Shows a high level overview of the OBP API:

![Open Bank Project Architecture](https://user-images.githubusercontent.com/485218/32835773-b1792a5e-ca07-11e7-8adc-e6ed21be94ab.png)






## Possible Deployment Scenarios

### Large Bank: Using Kafka and Remote Data
![](https://user-images.githubusercontent.com/485218/39924375-c9a0fa98-5527-11e8-93e1-e2a8c404e877.png)

See here for [OBP-API-Setup-for-Fault-Tolerance](https://github.com/OpenBankProject/OBP-API/wiki/OBP-API-Setup-for-Fault-Tolerance)

### Medium Bank: Direct Connector to CBS / ESB
![](https://user-images.githubusercontent.com/485218/39924377-ca088fc8-5527-11e8-895f-d13461232f88.png)

### Small Bank: Mapped Connector to RDBS Transaciton Store
![](https://user-images.githubusercontent.com/485218/39924376-c9d6ccb8-5527-11e8-8b7d-6b33bffce8a6.png)



### Transaction Request sequence diagram

![create transaction request v2 1 0](https://cloud.githubusercontent.com/assets/485218/20332003/5bdef6e6-aba9-11e6-9857-343079fc123c.png)


