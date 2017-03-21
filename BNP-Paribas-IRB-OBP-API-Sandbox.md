#### Hello!

This is a special page for the **BNP Paribas IRB** OBP API sandbox.

#### TL;DR 

Go here: [bnpparibas-irb OBP API Sandbox](https://bnpparibas-irb.openbankproject.com/)   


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
You will need to register your application [here](https://bnpparibas-irb.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recomended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***bnpparibas-irb.openbankproject.com*** !


#### API documentation
* For the current **stable** API version [see 1.4.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V1.4.0). 

* For the **next stable** API version [see 2.0.0](https://bnpparibas-irb-apiexplorer.openbankproject.com/?version=2.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

* For the latest version **(recomended)** [see 2.2.0](https://bnpparibas-irb-apiexplorer.openbankproject.com/?version=2.2.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:

          {
            "email":"rob.us.04@x.y",
            "password":"X!fa1272",
            "user_name":"Rob.Us.04"
          },
          {
            "email":"sue.us.04@x.y",
            "password":"X!5b6b00",
            "user_name":"Sue.Us.04"
          },
          {
            "email":"alf.us.04@x.y",
            "password":"X!ab2285",
            "user_name":"Alf.Us.04"
          },
          {
            "email":"emily.us.04@x.y",
            "password":"X!e4d005",
            "user_name":"Emily.Us.04"
          },
          {
            "email":"roby.tr.04@x.y",
            "password":"X!0d2345",
            "user_name":"Roby.Tr.04"
          },
          {
            "email":"suzan.tr.04@x.y",
            "password":"X!0f40b0",
            "user_name":"Suzan.Tr.04"
          },
          {
            "email":"asil.tr.04@x.y",
            "password":"X!11abd9",
            "user_name":"Asil.Tr.04"
          },
          {
            "email":"ela.tr.04@x.y",
            "password":"X!7dc97e",
            "user_name":"Ela.Tr.04"
          },
          {
            "email":"robert.pl.04@x.y",
            "password":"X!7b5309",
            "user_name":"Robert.Pl.04"
          },
          {
            "email":"susan.pl.04@x.y",
            "password":"X!0d4504",
            "user_name":"Susan.Pl.04"
          },
          {
            "email":"anil.pl.04@x.y",
            "password":"X!4eb65d",
            "user_name":"Anil.Pl.04"
          },
          {
            "email":"ellie.pl.04@x.y",
            "password":"X!dcb6b6",
            "user_name":"Ellie.Pl.04"
          },
          {
            "email":"robert.ua.04@x.y",
            "password":"X!31c5c8",
            "user_name":"Robert.Ua.04"
          },
          {
            "email":"susan.ua.04@x.y",
            "password":"X!318aa9",
            "user_name":"Susan.Ua.04"
          },
          {
            "email":"anil.ua.04@x.y",
            "password":"X!071a28",
            "user_name":"Anil.Ua.04"
          },
          {
            "email":"ellie.ua.04@x.y",
            "password":"X!58e88d",
            "user_name":"Ellie.Ua.04"
          },
          {
            "email":"robert.ma.04@x.y",
            "password":"X!c92004",
            "user_name":"Robert.Ma.04"
          },
          {
            "email":"susan.ma.04@x.y",
            "password":"X!71d039",
            "user_name":"Susan.Ma.04"
          },
          {
            "email":"anil.ma.04@x.y",
            "password":"X!5a9c70",
            "user_name":"Anil.Ma.04"
          },
          {
            "email":"ellie.ma.04@x.y",
            "password":"X!a6a01a",
            "user_name":"Ellie.Ma.04"
          },
          {
            "email":"robert.uk.04@x.y",
            "password":"X!416317",
            "user_name":"Robert.Uk.04"
          },
          {
            "email":"susan.uk.04@x.y",
            "password":"X!122716",
            "user_name":"Susan.Uk.04"
          },
          {
            "email":"anil.uk.04@x.y",
            "password":"X!827b2e",
            "user_name":"Anil.Uk.04"
          },
          {
            "email":"ellie.uk.04@x.y",
            "password":"X!9abea1",
            "user_name":"Ellie.Uk.04"
          }

Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://bnpparibas-irb-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).


#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its bnpparibas-irb.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://bnpparibas-irb.openbankproject.com/obp/v2.1.0
    200 OK

    https://bnpparibas-irb.openbankproject.com/obp/v2.1.0/
    404 Not Found

    https://bnpparibas-irb.openbankproject.com/obp/v2.1.0/banks
    200 OK

    https://bnpparibas-irb.openbankproject.com/obp/v2.1.0/banks/
    200 OK {"error":"error"}

    https://bnpparibas-irb.openbankproject.com/obp/v2.1.0/banks/bnpp-irb.01.fr.fr
    200 OK

    https://bnpparibas-irb.openbankproject.com/obp/v2.1.0/banks/bnpp-irb.01.fr.fr/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)


#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/) 

 