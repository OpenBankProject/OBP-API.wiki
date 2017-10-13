We use Liftweb, a highly secure web framework written in Scala: [liftweb security](http://seventhings.liftweb.net/security)

OBP has a built in [OAuth 1.0a Server](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). We have experimental support for OpenId Connect.

TESOBE and the community provide Apache / MIT style [OAuth ready client SDKs](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)

[Direct Login](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login) can be used in innovation contexts or for server side, trusted Apps.

[Gateway Login](https://github.com/OpenBankProject/OBP-API/wiki/Gateway-Login) can be used when an API Gateway authenticates the user and passes a trusted token to OBP API. 

In production, OBP storage can be separated from the API layer using AKKA. A message queue (e.g. Kafka) typically sits between OBP and the Core Banking system: [Deployment scenario, security separation](https://github.com/OpenBankProject/OBP-API/wiki/Open-Bank-Project-Architecture#possible-deployment-scenario)

Users gain access to Accounts and Transactions through being an "owner" of one or more accounts or by having access to one or more Views. See [here](https://apiexplorersandbox.openbankproject.com/?ignoredefcat=true&tags=View)

Users gain access to other API Endpoints via Roles which are granted via Entitlements. See [here](https://apiexplorersandbox.openbankproject.com/?ignoredefcat=true&tags=Role#2_0_0-addEntitlement)

Consumers (Apps) are managed by a set of API calls e.g. [Enable Disable Consumers](https://apiexplorersandbox.openbankproject.com/?ignoredefcat=true&tags=Role#2_1_0-enableDisableConsumers) 

The [OBP API Manager project](https://github.com/OpenBankProject/API-Manager/wiki) is used by bank staff to manage the API and uses OBP API calls under the hood.




