#### Hello!

This is a special page for the **The Jordan Ahli Bank** OBP API sandbox.

#### TL;DR 

Go here: [The Jordan Ahli Bank OBP API Sandbox](https://ahlisandbox.com/)   


#### Status
This document may be updated.

#### Overview
Open Bank Project is an open source API for banks that provides a RESTful interface for developers to build customer facing applications without needing to code for each bank or account type differently. You can use it as a flexible toolbox of data and services to help realise (a.k.a. hack!) your ideas together. For the hackathons, developers have access to *simulated* transaction data for imaginary customers that match certain customer profiles.   

#### What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM etc.. 

#### What data and services can I access?

This OBP instance contains simulated customer related data. 

#### Simulated Customer related data / APIs include:
 
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Onboard Customers (KYC etc.)

#### Application registration 
You will need to register your application [here](https://ahlisandbox.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***ahlisandbox.com*** !


#### API documentation

* For the latest version **(recomended)** [see 2.2.0](https://explorer.ahlisandbox.com/?version=2.2.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:

      {
         “user_name”:“Rami.Jo.02”,
         “password”:“X!f1473476”,
         “email”:“rami.jo.02@x.y”
       },{
         “user_name”:“Zahra.Jo.02”,
         “password”:“X!6719621e”,
         “email”:“zahra.jo.02@x.y”
       },{
         “user_name”:“Asil.Jo.02”,
         “password”:“X!6a68d9cc”,
         “email”:“asil.jo.02@x.y”
       },{
         “user_name”:“Alia.Jo.02”,
         “password”:“X!1d8153b9”,
         “email”:“alia.jo.02@x.y”
       }
Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://nbg-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its ahlisandbox.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://ahlisandbox.com/obp/v2.1.0
    200 OK

    https://ahlisandbox.com/obp/v2.1.0/
    404 Not Found

    https://ahlisandbox.com/obp/v2.1.0/banks
    200 OK

    https://ahlisandbox.com/obp/v2.1.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://ahlisandbox.com/obp/v2.1.0/banks/ahli.01.jo.jo
    200 OK

    https://ahlisandbox.com/obp/v2.1.0/banks/ahli.01.jo.jo/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)