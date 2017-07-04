#### Hello!

This is a special page for the **Société Générale** OBP API K sandbox.

#### TL;DR 

Go here: [Société Générale OBP API Sandbox K](https://socgen-k-api.openbankproject.com/)   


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
You will need to register your application [here](https://socgen-k-api.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recomended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***socgen-k-api.openbankproject.com*** !


#### API documentation

* For the latest version **(recomended)** [see 3.0.0](https://socgen-k-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:

```
Username      Password

1000203891    11111111111111111
Accounts X 2   Transactions

1000203892    123456                     
Accounts X 2   Transactions

1000203893    123456                             
Accounts X 1   Transactions

1000203894    123456                               
Accounts X 1   Transactions

1000203919    111111111111111111
Accounts X 3   
Only account 02010616997 has 6 transactions

1000203918    111111111111111111
Accounts X 4  
Only account 02010616996 has transactions (Note one very high transaction value)


1000203907    111111111111111111
Accounts X 4  
Only account 02010616976 has 5 transactions

1000203908    111111111111111111
Accounts X 2  
Only account 02010616978 has 5 transactions

1000203906    111111111111111111           
Accounts X 6   Only 1st account has 5 transaction and
5th account has 1 transaction

```

Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://socgen-k-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its socgen-k-api.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://socgen-k-api.openbankproject.com/obp/v2.1.0
    200 OK

    https://socgen-k-api.openbankproject.com/obp/v2.1.0/
    404 Not Found

    https://socgen-k-api.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://socgen-k-api.openbankproject.com/obp/v3.0.0/banks/
    200 OK {"error":"error"}

    https://socgen-k-api.openbankproject.com/obp/v3.0.0/banks/00100
    200 OK

    https://socgen-k-api.openbankproject.com/obp/v3.0.0/banks/00100/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)


#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)