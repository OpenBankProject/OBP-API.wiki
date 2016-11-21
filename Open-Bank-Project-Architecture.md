### Architecture Overview

Shows a high level overview of the OBP API:

![Open Bank Project Architecture](http://www.eviscape.com/static/uploads/2015/09/27/obp-system-apidays-new-logo-sept-2015-d593666bc6853f6e915c96169603a44a1dc3039c.png)






### Possible Deployment Scenario

Shows separation of core banking system and OBP storage from the OBP API layer:

![](https://cloud.githubusercontent.com/assets/485218/19124315/fa6a75fc-8b32-11e6-8ec9-8c091a0fc17a.png)

### OBP-API using OBP-JVM with Kafka/ActiveMQ etc.

Shows how [OBP-JVM](https://github.com/OpenBankProject/OBP-JVM/blob/master/README.md) is used by OBP-API for connecting to Kafka and other transports:

![](https://cloud.githubusercontent.com/assets/485218/19540678/0d8d2996-9659-11e6-8ba5-d2798b209f0c.png)


Another view of the same:

![](https://cloud.githubusercontent.com/assets/485218/19436851/6ecf9568-946a-11e6-89b9-6f7977dca4f5.png)

The OBP-JVM project is [here](https://github.com/OpenBankProject/OBP-JVM/blob/master/README.md)


### Transaction Request sequence diagram

![create transaction request v2 1 0](https://cloud.githubusercontent.com/assets/485218/20332003/5bdef6e6-aba9-11e6-9857-343079fc123c.png)


