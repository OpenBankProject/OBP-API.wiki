#### Hello!

This is a special page for the **Fincluye** OBP API sandbox.

#### TL;DR 

Go here: [Fincluye](https://fincluye.openbankproject.com/)   


#### Status
This document may be updated.

#### Overview
Open Bank Project is an open source API for banks that provides a RESTful interface for developers to build customer facing applications without needing to code for each bank or account type differently. You can use it as a flexible toolbox of data and services to help realise (a.k.a. hack!) your ideas together. For the hackathons, developers have access to *simulated* transaction data for imaginary customers that match certain customer profiles.   

#### What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM etc.. 

#### What data and services can I access?

This OBP instance contains a) Synthetic Customer, Account and Transaction data. b) Anonymised Cutomer Account and Transaction data. 

#### Simulated Customer related data / APIs include:
 
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Onboard Customers (KYC etc.)

#### Application registration 
You will need to register your application [here](https://fincluye.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.

#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***fincluye.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 4.0.0](https://fincluye-explorer.openbankproject.com/?version=4.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

These credentials give you access to ** synthetic sandbox data **

You can use Direct Login or OAuth 1:

    {
      "user_name":"Thiago.Fincluye.0001",
      "password":"X!72e3642e",
      "email":"thiago.fincluye.0001@x.y"
    },
    {
      "user_name":"Camila.Fincluye.0001",
      "password":"X!2b8b63a7",
      "email":"camila.fincluye.0001@x.y"
    },
    {
      "user_name":"Timo.Fincluye.0001",
      "password":"X!0e69c0f6",
      "email":"timo.fincluye.0001@x.y"
    },
    {
      "user_name":"Isabella.Fincluye.0001",
      "password":"X!17637fe6",
      "email":"isabella.fincluye.0001@x.y"
    },
    {
      "user_name":"Daniela.Fincluye.0001",
      "password":"X!96ec885a",
      "email":"daniela.fincluye.0001@x.y"
    },
    {
      "user_name":"Santiago.Fincluye.0001",
      "password":"X!e064fa32",
      "email":"santiago.fincluye.0001@x.y"
    },
    {
      "user_name":"Dylan.Fincluye.0001",
      "password":"X!937dc4c4",
      "email":"dylan.fincluye.0001@x.y"
    },
    {
      "user_name":"Mariana.Fincluye.0001",
      "password":"X!4a638439",
      "email":"mariana.fincluye.0001@x.y"
    },
    {
      "user_name":"Emma.Fincluye.0001",
      "password":"X!bf5e6d84",
      "email":"emma.fincluye.0001@x.y"
    },
    {
      "user_name":"Sebastian.Fincluye.0001",
      "password":"X!7c18ab71",
      "email":"sebastian.fincluye.0001@x.y"
    },
    {
      "user_name":"Gonzalo.Fincluye.0001",
      "password":"X!8aeb7954",
      "email":"gonzalo.fincluye.0001@x.y"
    },
    {
      "user_name":"Simon.Fincluye.0001",
      "password":"X!221d9510",
      "email":"simon.fincluye.0001@x.y"
    },
    {
      "user_name":"Matias.Fincluye.0001",
      "password":"X!db85f883",
      "email":"matias.fincluye.0001@x.y"
    },
    {
      "user_name":"Elisa.Fincluye.0001",
      "password":"X!d2577a15",
      "email":"elisa.fincluye.0001@x.y"
    },
    {
      "user_name":"Eleanor.Fincluye.0001",
      "password":"X!7f66a50b",
      "email":"eleanor.fincluye.0001@x.y"
    }




Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://fincluye-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### Power Users
The following are power user accounts on the sandbox which have permissions to create banks, create products etc.

            {
                "username": "power.user.0",
                "password": "X!16a99a40",
                "email": "power0@tesobe.com"
            },
            {
                "username": "power.user.1",
                "password": "X!16a99a41",
                "email": "power1@tesobe.com"
            },
            {
                "username": "power.user.2",
                "password": "X!16a99a42",
                "email": "power2@tesobe.com"
            },
            {
                "username": "power.user.3",
                "password": "X!16a99a43",
                "email": "power3@tesobe.com"
            },
            {
                "username": "power.user.4",
                "password": "X!16a99a44",
                "email": "power4@tesobe.com"
            },
            {
                "username": "power.user.5",
                "password": "X!16a99a45",
                "email": "power5@tesobe.com"
            },
            {
                "username": "power.user.6",
                "password": "X!16a99a46",
                "email": "power6@tesobe.com"
            },
            {
                "username": "power.user.7",
                "password": "X!16a99a47",
                "email": "power7@tesobe.com"
            },
            {
                "username": "power.user.8",
                "password": "X!16a99a48",
                "email": "power8@tesobe.com"
            },
            {
                "username": "power.user.9",
                "password": "X!16a99a49",
                "email": "power9@tesobe.com"
            }



#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its fincluye.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://fincluye.openbankproject.com/obp/v3.0.0
    200 OK

    https://fincluye.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://fincluye.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://fincluye.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)




#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
        
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)