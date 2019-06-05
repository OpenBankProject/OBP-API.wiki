#### Hello!

This is a special page for the **Praxia** OBP API sandbox.

#### TL;DR 

Go here: [Praxia API Sandbox](https://praxia.openbankproject.com/)   


#### Overview
Open Bank Project is an open source API for banks that provides a RESTful interface for developers to build customer facing applications without needing to code for each bank or account type differently. You can use it as a flexible toolbox of data and services to help realise your ideas. This sandbox contains *simulated* transaction data for imaginary customers that match certain customer profiles.   

#### What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM etc.. 

#### What data and services can I access?

This OBP instance contains simulated customer related data. You can create sandbox payments, customer, products and accounts. 

#### Using the OBP APIs you can:
 
* Get account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Onboard Customers (KYC etc.)
* Define Webhooks

#### Application registration 
You will need to register your application [here](https://praxia.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate during the hackathon context is to use [**Direct Login**](https://praxia-explorer.openbankproject.com/glossary#Direct-Login).

To use OAuth1 we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)

Both Direct Login and OAuth1 will allow you to access the dummy sandbox customer accounts we have created for you. 

You can also authenticate using your Google account and the Google OAuth 2 server (link to follow). Note that if you authenticate with your Google account, you will need to create your own accounts and transactions by making payments between accounts.
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***praxia.openbankproject.com*** !




#### API documentation

* For the latest version **(recommended)** [see 3.1.0](https://praxia-explorer.openbankproject.com/?version=3.1.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Power Users
The following are power user accounts on the sandbox which have the following entitlements


#### Customer logins

Developers can use the following logins to get access to dummy customer accounts and transactions.

    {
      "user_name":"Fotis.Praxia.0001",
      "password":"X!ea299c5a",
      "email":"fotis.praxia.0001@x.y"
    },
    {
      "user_name":"Vasiliki.Praxia.0001",
      "password":"X!1eef777e",
      "email":"vasiliki.praxia.0001@x.y"
    },
    {
      "user_name":"Nikos.Praxia.0001",
      "password":"X!7ce74cfa",
      "email":"nikos.praxia.0001@x.y"
    },
    {
      "user_name":"Aggeliki.Praxia.0001",
      "password":"X!b35c7066",
      "email":"aggeliki.praxia.0001@x.y"
    },
    {
      "user_name":"Barbra.Praxia.0001",
      "password":"X!8465b454",
      "email":"barbra.praxia.0001@x.y"
    },
    {
      "user_name":"Christos.Praxia.0001",
      "password":"X!c57b6b0e",
      "email":"christos.praxia.0001@x.y"
    },
    {
      "user_name":"Denes.Praxia.0001",
      "password":"X!86135cc0",
      "email":"denes.praxia.0001@x.y"
    },
    {
      "user_name":"Filippa.Praxia.0001",
      "password":"X!401feeb0",
      "email":"filippa.praxia.0001@x.y"
    },
    {
      "user_name":"Angelique.Praxia.0001",
      "password":"X!c9f970e1",
      "email":"angelique.praxia.0001@x.y"
    },
    {
      "user_name":"Aesop.Praxia.0001",
      "password":"X!1183c289",
      "email":"aesop.praxia.0001@x.y"
    },
    {
      "user_name":"Pericles.Praxia.0001",
      "password":"X!c07718dd",
      "email":"pericles.praxia.0001@x.y"
    },
    {
      "user_name":"Simon.Praxia.0001",
      "password":"X!7b5204d2",
      "email":"simon.praxia.0001@x.y"
    },
    {
      "user_name":"George.Praxia.0001",
      "password":"X!44f7e26b",
      "email":"george.praxia.0001@x.y"
    },
    {
      "user_name":"Elias.Praxia.0001",
      "password":"X!7b14b2f0",
      "email":"elias.praxia.0001@x.y"
    },
    {
      "user_name":"Eleanor.Praxia.0001",
      "password":"X!00a45a13",
      "email":"eleanor.praxia.0001@x.y"
    }   


Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://praxia-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).



#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its praxia.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://praxia.openbankproject.com/obp/v3.0.0
    200 OK

    https://praxia.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://praxia.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://praxia.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://praxia.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au
    200 OK

    https://praxia.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
        
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)