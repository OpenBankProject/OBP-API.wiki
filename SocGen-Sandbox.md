####Hello!

This is a special page for the **Société Générale** OBP API sandbox.

####TL;DR 

Go here: [Société Générale OBP API Sandbox](https://socgen-p-api.openbankproject.com/)   


####Status
This document may be updated.

####Overview
Open Bank Project is an open source API for banks that provides a RESTful interface for developers to build customer facing applications without needing to code for each bank or account type differently. You can use it as a flexible toolbox of data and services to help realise (a.k.a. hack!) your ideas together. For the hackathons, developers have access to *simulated* transaction data for imaginary customers that match certain customer profiles.   

####What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM etc.. 

####What data and services can I access?

This OBP instance contains simulated customer related data. 

####Simulated Customer related data / APIs include:
 
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Onboard Customers (KYC etc.)

####Application registration 
You will need to register your application [here](https://socgen-p-api.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


####Direct Login and OAuth

The recomended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***socgen-p-api.openbankproject.com*** !


####API documentation
* For the current **stable** API version [see 1.4.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-v2.1.0). 

* For the **next stable** API version [see 2.0.0](https://socgen-p-explorer.openbankproject.com/?version=2.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

* For the latest version **(recomended)** [see 2.1.0](https://socgen-p-explorer.openbankproject.com/?version=2.1.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

####Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:

            {"email":"robin.x5.x5@example.com",
            "password":"4a6dd0",
            "display_name":"Robin X5 X5"
          },{
            "email":"suzanne.x5.x5@example.com",
            "password":"6e1c54",
            "display_name":"Suzanne X5 X5"
          },{
            "email":"nathan.x5.x5@example.com",
            "password":"30e93f",
            "display_name":"Nathan X5 X5"
          },{
            "email":"ellie.x5.x5@example.com",
            "password":"709b17",
            "display_name":"Ellie X5 X5"
          },{
            "email":"robin.y5.y5@example.com",
            "password":"407e71",
            "display_name":"Robin Y5 Y5"
          },{
            "email":"suzanne.y5.y5@example.com",
            "password":"976ddd",
            "display_name":"Suzanne Y5 Y5"
          },{
            "email":"nathan.y5.y5@example.com",
            "password":"fac95f",
            "display_name":"Nathan Y5 Y5"
          },{
            "email":"ellie.y5.y5@example.com",
            "password":"572fe2",
            "display_name":"Ellie Y5 Y5"
          },{
            "email":"robert.h5.h5@example.com",
            "password":"34e474",
            "display_name":"Robert H5 H5"
          },{
            "email":"susan.h5.h5@example.com",
            "password":"d3378d",
            "display_name":"Susan H5 H5"
          },{
            "email":"anil.h5.h5@example.com",
            "password":"fc677d",
            "display_name":"Anil H5 H5"
          },{
            "email":"ellie.h5.h5@example.com",
            "password":"8e654d",
            "display_name":"Ellie H5 H5"
          }


Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://op-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).


####FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its socgen-p-api.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://socgen-p-api.openbankproject.com/obp/v2.1.0
    200 OK

    https://socgen-p-api.openbankproject.com/obp/v2.1.0/
    404 Not Found

    https://socgen-p-api.openbankproject.com/obp/v2.1.0/banks
    200 OK

    https://socgen-p-api.openbankproject.com/obp/v2.1.0/banks/
    200 OK {"error":"error"}

    https://socgen-p-api.openbankproject.com/obp/v2.1.0/banks/sgxx-bank-x
    200 OK

    https://socgen-p-api.openbankproject.com/obp/v2.1.0/banks/sgxx-bank-x/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)


####Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)