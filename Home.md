Welcome to the OBP-API wiki!

* [REST API V2.0.0 STABLE](https://apiexplorersandbox.openbankproject.com/?version=2.0.0)

* [REST API V2.1.0 DRAFT](https://apiexplorersandbox.openbankproject.com/?version=2.1.0)

* [REST API V3.0.0 STABLE](https://apiexplorersandbox.openbankproject.com/?version=3.0.0)

* [REST API V4.0.0 BLEEDING-EDGE](https://apiexplorersandbox.openbankproject.com/?version=4.0.0)

* [Sandbox](https://github.com/OpenBankProject/OBP-API/wiki/Sandbox)

* [Overview diagram of OBP Architecture](https://github.com/OpenBankProject/OBP-API/wiki/Open-Bank-Project-Architecture)

* [Authentication](https://github.com/OpenBankProject/OBP-API/wiki/Authentication)

* [Security links](https://github.com/OpenBankProject/OBP-API/wiki/Security)

* [Licences / Legal](https://github.com/OpenBankProject/OBP-API/wiki/OBP-Licences)

#### Application registration
OBP protected resources use OAuth. You can use one of our sandboxes [(register here)](https://apisandbox.openbankproject.com/consumer-registration) to test.
You will get a consumer key and consumer secret for the calls requiring OAuth authentication.

#### OAuth
The best way to get started with OBP and OAuth is probably to fork one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS). They take care of the basic OAuth flow. 

#### Direct Login / JWT
For hackathons and highly trusted applicaitons we offer a "direct login" using JWT. See this [direct login documentation page](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login) or [the SDK page for a code example](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS) 


We're sometimes asked about OAuth 1 and 2. So far we stick with OAuth 1.0a because it's stable ([RFC](https://tools.ietf.org/html/rfc5849)) is used by the likes of Twitter and Mastercard and according to the lead author of OAuth is more secure than OAuth2. For more info, see [OAuth 2 and the road to hell](http://hueniverse.com/2012/07/26/oauth-2-0-and-the-road-to-hell/) or [this stack overflow article](http://stackoverflow.com/questions/4113934/how-is-oauth-2-different-from-oauth-1)

#### Customer Logins

For the general sandbox see: https://github.com/OpenBankProject/OBP-API/wiki/Sandbox#example-customer-logins
