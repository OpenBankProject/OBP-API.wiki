#### Hello!

Welcome! This page is about the **International Finance Corporation** OBP API sandbox.

#### TL;DR

Useful links and minimal instructions:

1) The OBP API:

https://ifcsandbox.openbankproject.com/

2) The API Explorer:

https://ifcsandbox-explorer.openbankproject.com

3) Example data on Social Finance (An App to browse the transactions, edit counterparties etc.):

https://ifcsandbox-sofit.openbankproject.com/

Login with the credentials below or more examples below
 
        username / password : Robert.Uk.33 / X!9664614a

4) The latest DRAFT and STABLE APIs endpoints are:

https://ifcsandbox.openbankproject.com/obp/v4.0.0

https://ifcsandbox.openbankproject.com/obp/v3.1.0

5) Questions:

Join our Slack channel via this link: https://slack.openbankproject.com/

### Colombian SFC Open Banking OBP APIs:

The Swagger file of the Colombian Open Banking OBP APIs can be found here: https://static.openbankproject.com/ifc/swagger/OBP-Bank-Product-Swagger-20210910-16_43.json

A copy of the SFC Swagger file has been uploaded here: https://app.swaggerhub.com/apis/tesobeobp/sfc-fees_api/v4.0.0

SFC Code Examples:
https://github.com/OpenBankProject/OBP-API/wiki/SFC-Code-Examples


Now,

A) Register as a developer using 1 above.

B) Build your App! See the [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS) to help you!

C) Login as an Example Bank Customer (see more logins below) so your App has access to customer data. You may need to first logout on 1 above as you may already be logged in as a developer! 

The logins above and below are valid for *all three* services since 2 and 3 above are Apps that authenticate against the API using OAuth just like any other App.

#### Overview
Open Bank Project is an open source API for banks providing a common RESTful interface for developers to build customer facing applications. You can use it as a flexible toolbox of data and services to help realise (a.k.a. hack!) your ideas together. For the hackathons, developers have access to *simulated* transaction data for imaginary customers.   

#### What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM etc.. 

#### What data and services can I access?
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Access Customer messages
* Access data related to branches, ATMs and financial products


#### API Endpoint:
[https://ifcsandbox.openbankproject.com/obp/v4.0.0](https://ifcsandbox.openbankproject.com/obp/v4.0.0)

#### API Explorer:
Use the [OBP API Explorer](https://ifcsandbox-explorer.openbankproject.com) to browse and test the API.



#### This OBP instance contains simulated test accounts for test banks: 
* [Bank X](https://ifcsandbox-explorer.openbankproject.com/?bank_id=obp-bankx-n)
* [Bank Y](https://ifcsandbox-explorer.openbankproject.com/?bank_id=obp-banky-n) 




#### Important Note to Developers:
In order to build and test your Apps, you will use **two** different logins:

* 1) Your developer login to get your API keys (see Application registration below)
* 2) One or more simulated customer logins to access transaction data etc. (See customer logins below)


#### Application registration 
Please register your application [here](https://ifcsandbox.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** authentication.


#### OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Make sure you use the correct domain in all calls i.e. for this sandbox use: **ifcsandbox.openbankproject.com** !

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: rbs...  ?

    A: No, its ifcsandbox.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://ifcsandbox.openbankproject.com/obp/v4.0.0
    200 OK

    https://ifcsandbox.openbankproject.com/obp/v4.0.0/
    404 Not Found

    https://ifcsandbox.openbankproject.com/obp/v4.0.0/banks
    200 OK

    https://ifcsandbox.openbankproject.com/obp/v4.0.0/banks/
    200 OK {"error":"error"}

    https://ifcsandbox.openbankproject.com/obp/v4.0.0/banks/trn.31.uk.uk
    200 OK

    https://ifcsandbox.openbankproject.com/obp/v4.0.0/banks/trn.31.uk.uk/
    404 Not Found

*   Q: I'm getting 404s when POSTing

    A: Check you have the correct JSON body, headers and encoding. If in doubt, see an example [here](https://github.com/OpenBankProject/Hello-OBP-OAuth1.0a-Python/blob/master/hello_payments.py) 

*   Q: Why am I not seeing any data for the test user?

    A: Make sure you are using the correct bank_id/account_id for the user. Use the OBP API Explorer to [check](https://ifcsandbox-explorer.openbankproject.com)

*   Q: It still doesn't work. Why?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this. Also you may like to [use this tutorial on OAuth](http://obp.sckhoo.com/)


#### API documentation

* See the [OBP API Explorer](https://ifcsandbox-explorer.openbankproject.com) to browse and test the API.


#### Customer logins

Here are some simulated customer logins to test your App / Authentication flow 

(use [API Explorer](https://ifcsandbox-explorer.openbankproject.com) to see which banks each user has accounts at): 

`
  "users":[
    {
      "user_name":"Robert.Uk.02",
      "password":"X!6c22bdd0",
      "email":"robert.uk.02@x.y"
    },
    {
      "user_name":"Susan.Uk.02",
      "password":"X!db77f9dd",
      "email":"susan.uk.02@x.y"
    },
    {
      "user_name":"Anil.Uk.02",
      "password":"X!c5e1f065",
      "email":"anil.uk.02@x.y"
    },
    {
      "user_name":"Ellie.Uk.02",
      "password":"X!6817467d",
      "email":"ellie.uk.02@x.y"
    },
    {
      "user_name":"Rosalie.Uk.02",
      "password":"X!e927257e",
      "email":"rosalie.uk.02@x.y"
    },
    {
      "user_name":"Chris.Uk.02",
      "password":"X!da99889e",
      "email":"chris.uk.02@x.y"
    },
    {
      "user_name":"Dennis.Uk.02",
      "password":"X!da78337b",
      "email":"dennis.uk.02@x.y"
    },
    {
      "user_name":"Jane.Uk.02",
      "password":"X!2a7f4a22",
      "email":"jane.uk.02@x.y"
    },
    {
      "user_name":"Emma.Uk.02",
      "password":"X!e4bd31a3",
      "email":"emma.uk.02@x.y"
    },
    {
      "user_name":"Sebastien.Uk.02",
      "password":"X!7849fa7c",
      "email":"sebastien.uk.02@x.y"
    },
    {
      "user_name":"Wim.Uk.02",
      "password":"X!7321f8da",
      "email":"wim.uk.02@x.y"
    },
    {
      "user_name":"Simon.Uk.02",
      "password":"X!62ebee42",
      "email":"simon.uk.02@x.y"
    },
    {
      "user_name":"Jean.paul.Uk.02",
      "password":"X!be8006c6",
      "email":"jean.paul.uk.02@x.y"
    },
    {
      "user_name":"Elise.Uk.02",
      "password":"X!e47bb5f1",
      "email":"elise.uk.02@x.y"
    },
    {
      "user_name":"Eleanor.Uk.02",
      "password":"X!fd910cc3",
      "email":"eleanor.uk.02@x.y"
    },
    {
      "user_name":"Thiago.Ifc.02",
      "password":"X!1cde22f7",
      "email":"thiago.ifc.02@x.y"
    },
    {
      "user_name":"Camila.Ifc.02",
      "password":"X!da5ff680",
      "email":"camila.ifc.02@x.y"
    },
    {
      "user_name":"Timo.Ifc.02",
      "password":"X!0647b5c3",
      "email":"timo.ifc.02@x.y"
    },
    {
      "user_name":"Isabella.Ifc.02",
      "password":"X!47793e57",
      "email":"isabella.ifc.02@x.y"
    },
    {
      "user_name":"Daniela.Ifc.02",
      "password":"X!d1e184bc",
      "email":"daniela.ifc.02@x.y"
    },
    {
      "user_name":"Santiago.Ifc.02",
      "password":"X!9676657a",
      "email":"santiago.ifc.02@x.y"
    },
    {
      "user_name":"Dylan.Ifc.02",
      "password":"X!b14e118f",
      "email":"dylan.ifc.02@x.y"
    },
    {
      "user_name":"Mariana.Ifc.02",
      "password":"X!967ff38a",
      "email":"mariana.ifc.02@x.y"
    },
    {
      "user_name":"Emma.Ifc.02",
      "password":"X!485b37ab",
      "email":"emma.ifc.02@x.y"
    },
    {
      "user_name":"Sebastian.Ifc.02",
      "password":"X!2b918944",
      "email":"sebastian.ifc.02@x.y"
    },
    {
      "user_name":"Gonzalo.Ifc.02",
      "password":"X!0e7914d7",
      "email":"gonzalo.ifc.02@x.y"
    },
    {
      "user_name":"Simon.Ifc.02",
      "password":"X!9e51b24c",
      "email":"simon.ifc.02@x.y"
    },
    {
      "user_name":"Matias.Ifc.02",
      "password":"X!7d2b52b1",
      "email":"matias.ifc.02@x.y"
    },
    {
      "user_name":"Elisa.Ifc.02",
      "password":"X!5395668c",
      "email":"elisa.ifc.02@x.y"
    },
    {
      "user_name":"Eleanor.Ifc.02",
      "password":"X!16963999",
      "email":"eleanor.ifc.02@x.y"
    },
    {
      "user_name":"Thiago.Tuya.02",
      "password":"X!3ca6cd9b",
      "email":"thiago.tuya.02@x.y"
    },
    {
      "user_name":"Camila.Tuya.02",
      "password":"X!6ec297bc",
      "email":"camila.tuya.02@x.y"
    },
    {
      "user_name":"Timo.Tuya.02",
      "password":"X!db912a57",
      "email":"timo.tuya.02@x.y"
    },
    {
      "user_name":"Isabella.Tuya.02",
      "password":"X!1998a483",
      "email":"isabella.tuya.02@x.y"
    },
    {
      "user_name":"Daniela.Tuya.02",
      "password":"X!f8f7382f",
      "email":"daniela.tuya.02@x.y"
    },
    {
      "user_name":"Santiago.Tuya.02",
      "password":"X!7b358182",
      "email":"santiago.tuya.02@x.y"
    },
    {
      "user_name":"Dylan.Tuya.02",
      "password":"X!69250a35",
      "email":"dylan.tuya.02@x.y"
    },
    {
      "user_name":"Mariana.Tuya.02",
      "password":"X!11e3cf7b",
      "email":"mariana.tuya.02@x.y"
    },
    {
      "user_name":"Emma.Tuya.02",
      "password":"X!5da5c661",
      "email":"emma.tuya.02@x.y"
    },
    {
      "user_name":"Sebastian.Tuya.02",
      "password":"X!f7ec7c2c",
      "email":"sebastian.tuya.02@x.y"
    },
    {
      "user_name":"Gonzalo.Tuya.02",
      "password":"X!b5dd5964",
      "email":"gonzalo.tuya.02@x.y"
    },
    {
      "user_name":"Simon.Tuya.02",
      "password":"X!4aba33c4",
      "email":"simon.tuya.02@x.y"
    },
    {
      "user_name":"Matias.Tuya.02",
      "password":"X!c98cee70",
      "email":"matias.tuya.02@x.y"
    },
    {
      "user_name":"Elisa.Tuya.02",
      "password":"X!68be296e",
      "email":"elisa.tuya.02@x.y"
    },
    {
      "user_name":"Eleanor.Tuya.02",
      "password":"X!a017d1a5",
      "email":"eleanor.tuya.02@x.y"
    }
  ]
`


---
To get different logins just for you / your team please ask a member of the Open Bank Project team. 

You can use this [application](https://ifcsandbox-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/passwords).

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**

    Slack: [openbankproject.slack.com/](https://openbankproject.slack.com/) Please email or tweet us for access
