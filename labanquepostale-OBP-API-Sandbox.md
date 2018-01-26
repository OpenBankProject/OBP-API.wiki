#### Hello!

This is a special page for the **La Banque Postale** OBP API sandbox.

#### TL;DR 

Go here: [La Banque Postale](https://labanquepostale.openbankproject.com/)   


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
You will need to register your application [here](https://labanquepostale.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***labanquepostale.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 3.0.0](https://labanquepostale-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:


      {
        "user_name":"Robin.Lbp.43",
        "password":"X!e4555f05",
        "email":"robin.lbp.43@x.y"
      },{
        "user_name":"Suzanne.Lbp.43",
        "password":"X!ca112a99",
        "email":"suzanne.lbp.43@x.y"
      },{
        "user_name":"Nathan.Lbp.43",
        "password":"X!6b4766d6",
        "email":"nathan.lbp.43@x.y"
      },{
        "user_name":"Elise.Lbp.43",
        "password":"X!f654f044",
        "email":"elise.lbp.43@x.y"
      }, {
        "user_name":"Robin.Lbp.53",
        "password":"X!3ea02826",
        "email":"robin.lbp.53@x.y"
      },{
        "user_name":"Suzanne.Lbp.53",
        "password":"X!99701fd4",
        "email":"suzanne.lbp.53@x.y"
      },{
        "user_name":"Nathan.Lbp.53",
        "password":"X!7f71f87f",
        "email":"nathan.lbp.53@x.y"
      },{
        "user_name":"Chloe.Lbp.53",
        "password":"X!5d08e800",
        "email":"chloe.lbp.53@x.y"
      },{
        "user_name":"Rosalie.Lbp.53",
        "password":"X!69d87880",
        "email":"rosalie.lbp.53@x.y"
      },{
        "user_name":"Chris.Lbp.53",
        "password":"X!af8cf289",
        "email":"chris.lbp.53@x.y"
      },{
        "user_name":"Denis.Lbp.53",
        "password":"X!c632d351",
        "email":"denis.lbp.53@x.y"
      },{
        "user_name":"Sophie.Lbp.53",
        "password":"X!8999e630",
        "email":"sophie.lbp.53@x.y"
      },{
        "user_name":"Emma.Lbp.53",
        "password":"X!0ee05140",
        "email":"emma.lbp.53@x.y"
      },{
        "user_name":"Sebastien.Lbp.53",
        "password":"X!d9cb2394",
        "email":"sebastien.lbp.53@x.y"
      },{
        "user_name":"Wim.Lbp.53",
        "password":"X!77b545b6",
        "email":"wim.lbp.53@x.y"
      },{
        "user_name":"Simon.Lbp.53",
        "password":"X!1593234f",
        "email":"simon.lbp.53@x.y"
      },{
        "user_name":"Jean-paul.Lbp.53",
        "password":"X!e2795bed",
        "email":"jean-paul.lbp.53@x.y"
      },{
        "user_name":"Elise.Lbp.53",
        "password":"X!a6925b5e",
        "email":"elise.lbp.53@x.y"
      },{
        "user_name":"Eleanor.Lbp.53",
        "password":"X!8d49fbdb",
        "email":"eleanor.lbp.53@x.y"
      }


Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://labanquepostale-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its labanquepostale.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://labanquepostale.openbankproject.com/obp/v3.0.0
    200 OK

    https://labanquepostale.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://labanquepostale.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://labanquepostale.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://labanquepostale.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au
    200 OK

    https://labanquepostale.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)