####Hello!

This is a special page for the **OP Bank** OBP API sandbox.  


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

For the API documentation, please see the link below. 

####Application registration 
You will need to register your application [here](https://op.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


####Direct Login and OAuth

The recomended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***op.openbankproject.com*** !

####FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its op.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://op.openbankproject.com/obp/v1.4.0
    200 OK

    https://op.openbankproject.com/obp/v1.4.0/
    404 Not Found

    https://op.openbankproject.com/obp/v1.4.0/banks
    200 OK

    https://op.openbankproject.com/obp/v1.4.0/banks/
    200 OK {"error":"error"}

    https://op.openbankproject.com/obp/v1.4.0/banks/OP-xx-a1
    200 OK

    https://op.openbankproject.com/obp/v1.4.0/banks/OP-xx-a1/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this.


####API documentation
* For the current **stable** API version [see 1.4.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V1.4.0). 

* For the latest version **(recomended)** [see 2.0.0](https://op-apiexplorer.openbankproject.com/?version=2.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

####Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:

      {
        "email":"jaakkima.fi.02@example.com",
        "password":"374435",
        "display_name":"Jaakkima Fi.02"
      },{
        "email":"helmi.fi.02@example.com",
        "password":"9ff1ac",
        "display_name":"Helmi Fi.02"
      },{
        "email":"daavid.fi.02@example.com",
        "password":"872490",
        "display_name":"Daavid Fi.02"
      },{
        "email":"katja.fi.02@example.com",
        "password":"97e572",
        "display_name":"Katja Fi.02"
      }


Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://op-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

####Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/) 

 