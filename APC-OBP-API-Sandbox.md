#### Hello!

This is a special page for the **Australian Payments Council** OBP API sandbox.

#### TL;DR 

Go here: [Australian Payments Council Sandbox](https://apc.openbankproject.com/)   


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
You will need to register your application [here](https://apc.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***apc.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 3.0.0](https://apc-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:

        [{
          "user_name":"Robert.Uk.01",
          "password":"X!0cffd98f",
          "email":"robert.uk.01@x.y"
        },{
          "user_name":"Susan.Uk.01",
          "password":"X!311ce9dc",
          "email":"susan.uk.01@x.y"
        },{
          "user_name":"Anil.Uk.01",
          "password":"X!c0f7cdf7",
          "email":"anil.uk.01@x.y"
        },{
          "user_name":"Ellie.Uk.01",
          "password":"X!898c444f",
          "email":"ellie.uk.01@x.y"
        },{
          "user_name":"Robert.Anz.01",
          "password":"X!f98b6237",
          "email":"robert.anz.01@x.y"
        },{
          "user_name":"Susan.Anz.01",
          "password":"X!9a016d94",
          "email":"susan.anz.01@x.y"
        },{
          "user_name":"Anil.Anz.01",
          "password":"X!6eb189e1",
          "email":"anil.anz.01@x.y"
        },{
          "user_name":"Ellie.Anz.01",
          "password":"X!ef92de69",
          "email":"ellie.anz.01@x.y"
        },{
          "user_name":"Robert.Bendigo.01",
          "password":"X!cc95dede",
          "email":"robert.bendigo.01@x.y"
        },{
          "user_name":"Susan.Bendigo.01",
          "password":"X!2e622576",
          "email":"susan.bendigo.01@x.y"
        },{
          "user_name":"Anil.Bendigo.01",
          "password":"X!85385a30",
          "email":"anil.bendigo.01@x.y"
        },{
          "user_name":"Ellie.Bendigo.01",
          "password":"X!8f561d99",
          "email":"ellie.bendigo.01@x.y"
        },{
          "user_name":"Robert.Cba.01",
          "password":"X!f967dba3",
          "email":"robert.cba.01@x.y"
        },{
          "user_name":"Susan.Cba.01",
          "password":"X!3cc9a979",
          "email":"susan.cba.01@x.y"
        },{
          "user_name":"Anil.Cba.01",
          "password":"X!afcf7089",
          "email":"anil.cba.01@x.y"
        },{
          "user_name":"Ellie.Cba.01",
          "password":"X!5cebd05c",
          "email":"ellie.cba.01@x.y"
        },{
          "user_name":"Robert.Coles.01",
          "password":"X!5462a711",
          "email":"robert.coles.01@x.y"
        },{
          "user_name":"Susan.Coles.01",
          "password":"X!d05ba79c",
          "email":"susan.coles.01@x.y"
        },{
          "user_name":"Anil.Coles.01",
          "password":"X!bead9756",
          "email":"anil.coles.01@x.y"
        },{
          "user_name":"Ellie.Coles.01",
          "password":"X!afd870b7",
          "email":"ellie.coles.01@x.y"
        },{
          "user_name":"Robert.Cuscal.01",
          "password":"X!5c20e368",
          "email":"robert.cuscal.01@x.y"
        },{
          "user_name":"Susan.Cuscal.01",
          "password":"X!47c82200",
          "email":"susan.cuscal.01@x.y"
        },{
          "user_name":"Anil.Cuscal.01",
          "password":"X!7ae6bb5d",
          "email":"anil.cuscal.01@x.y"
        },{
          "user_name":"Ellie.Cuscal.01",
          "password":"X!94a2034b",
          "email":"ellie.cuscal.01@x.y"
        },{
          "user_name":"Robert.Eftpos.01",
          "password":"X!e2c92fae",
          "email":"robert.eftpos.01@x.y"
        },{
          "user_name":"Susan.Eftpos.01",
          "password":"X!6a0063c3",
          "email":"susan.eftpos.01@x.y"
        },{
          "user_name":"Anil.Eftpos.01",
          "password":"X!8622bb0b",
          "email":"anil.eftpos.01@x.y"
        },{
          "user_name":"Ellie.Eftpos.01",
          "password":"X!626c841a",
          "email":"ellie.eftpos.01@x.y"
        },{
          "user_name":"Robert.Mastercard.01",
          "password":"X!8723ac5f",
          "email":"robert.mastercard.01@x.y"
        },{
          "user_name":"Susan.Mastercard.01",
          "password":"X!153d42af",
          "email":"susan.mastercard.01@x.y"
        },{
          "user_name":"Anil.Mastercard.01",
          "password":"X!8c508401",
          "email":"anil.mastercard.01@x.y"
        },{
          "user_name":"Ellie.Mastercard.01",
          "password":"X!acd1d4bc",
          "email":"ellie.mastercard.01@x.y"
        },{
          "user_name":"Robert.Nab.01",
          "password":"X!e45b5481",
          "email":"robert.nab.01@x.y"
        },{
          "user_name":"Susan.Nab.01",
          "password":"X!c6774d28",
          "email":"susan.nab.01@x.y"
        },{
          "user_name":"Anil.Nab.01",
          "password":"X!0250687d",
          "email":"anil.nab.01@x.y"
        },{
          "user_name":"Ellie.Nab.01",
          "password":"X!c35f31aa",
          "email":"ellie.nab.01@x.y"
        },{
          "user_name":"Robert.Rba.01",
          "password":"X!95ca9b6a",
          "email":"robert.rba.01@x.y"
        },{
          "user_name":"Susan.Rba.01",
          "password":"X!97ed7fa2",
          "email":"susan.rba.01@x.y"
        },{
          "user_name":"Anil.Rba.01",
          "password":"X!7bbe2a47",
          "email":"anil.rba.01@x.y"
        },{
          "user_name":"Ellie.Rba.01",
          "password":"X!8ef5bba3",
          "email":"ellie.rba.01@x.y"
        },{
          "user_name":"Robert.Suncorp.01",
          "password":"X!781a13f1",
          "email":"robert.suncorp.01@x.y"
        },{
          "user_name":"Susan.Suncorp.01",
          "password":"X!eddecaf5",
          "email":"susan.suncorp.01@x.y"
        },{
          "user_name":"Anil.Suncorp.01",
          "password":"X!9951e699",
          "email":"anil.suncorp.01@x.y"
        },{
          "user_name":"Ellie.Suncorp.01",
          "password":"X!8e922ba9",
          "email":"ellie.suncorp.01@x.y"
        },{
          "user_name":"Robert.Tyro.01",
          "password":"X!e91db950",
          "email":"robert.tyro.01@x.y"
        },{
          "user_name":"Susan.Tyro.01",
          "password":"X!722a7a0c",
          "email":"susan.tyro.01@x.y"
        },{
          "user_name":"Anil.Tyro.01",
          "password":"X!0a0c5e50",
          "email":"anil.tyro.01@x.y"
        },{
          "user_name":"Ellie.Tyro.01",
          "password":"X!f76e7acf",
          "email":"ellie.tyro.01@x.y"
        },{
          "user_name":"Robert.Westpac.01",
          "password":"X!5913dbc8",
          "email":"robert.westpac.01@x.y"
        },{
          "user_name":"Susan.Westpac.01",
          "password":"X!fc5c17ed",
          "email":"susan.westpac.01@x.y"
        },{
          "user_name":"Anil.Westpac.01",
          "password":"X!d4e8e7cd",
          "email":"anil.westpac.01@x.y"
        },{
          "user_name":"Ellie.Westpac.01",
          "password":"X!9b26dbbc",
          "email":"ellie.westpac.01@x.y"
        }]

Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://apc-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its apc.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://apc.openbankproject.com/obp/v3.0.0
    200 OK

    https://apc.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://apc.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://apc.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://apc.openbankproject.com/obp/v3.0.0/banks/apc.01.com.au
    200 OK

    https://apc.openbankproject.com/obp/v3.0.0/banks/apc.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)