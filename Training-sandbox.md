#### Hello!

Welcome! This page is about the **Training** OBP API sandbox.

#### TL;DR

Useful links and minimal instructions:

1) The OBP API:

https://training.openbankproject.com/

2) The API Explorer:

https://training-explorer.openbankproject.com

3) Example data on Social Finance (An App to browse the transactions, edit counterparties etc.):

https://training-sofit.openbankproject.com/

Login with the credentials below or more examples below
 
    username / password : robert.uk.29@example.com / d9c663

4) The latest (at 27 Jan 2019) STABLE and DRAFT APIs endpoints are:

https://training.openbankproject.com/obp/v4.0.0

https://training.openbankproject.com/obp/v3.1.0

5) Questions:

Join our slack channel via this link: https://slack.openbankproject.com/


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
[https://training.openbankproject.com/obp/v4.0.0](https://training.openbankproject.com/obp/v4.0.0)

#### API Explorer:
Use the [OBP API Explorer](https://training-explorer.openbankproject.com) to browse and test the API.



#### This OBP instance contains simulated test accounts for test banks: 
* [Bank X](https://training-explorer.openbankproject.com/?bank_id=obp-bankx-n)
* [Bank Y](https://training-explorer.openbankproject.com/?bank_id=obp-banky-n) 

#### Public Data
Some sandbox data has a public view available, which does not require OAuth to access. For example, here is a list of transactions: 
https://training.openbankproject.com/obp/v4.0.0/banks/trn.31.uk.uk/accounts/savings-kids-john/public/transactions


#### Important Note to Developers:
In order to build and test your Apps, you will use **two** different logins:

* 1) Your developer login to get your API keys (see Application registration below)
* 2) One or more simulated customer logins to access transaction data etc. (See customer logins below)


#### Application registration 
Please register your application [here](https://training.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** authentication.


#### OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Make sure you use the correct domain in all calls i.e. for this sandbox use: **training.openbankproject.com** !

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: rbs...  ?

    A: No, its training.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://training.openbankproject.com/obp/v4.0.0
    200 OK

    https://training.openbankproject.com/obp/v4.0.0/
    404 Not Found

    https://training.openbankproject.com/obp/v4.0.0/banks
    200 OK

    https://training.openbankproject.com/obp/v4.0.0/banks/
    200 OK {"error":"error"}

    https://training.openbankproject.com/obp/v4.0.0/banks/trn.31.uk.uk
    200 OK

    https://training.openbankproject.com/obp/v4.0.0/banks/trn.31.uk.uk/
    404 Not Found

*   Q: I'm getting 404s when POSTing

    A: Check you have the correct JSON body, headers and encoding. If in doubt, see an example [here](https://github.com/OpenBankProject/Hello-OBP-OAuth1.0a-Python/blob/master/hello_payments.py) 

*   Q: Why am I not seeing any data for the test user?

    A: Make sure you are using the correct bank_id/account_id for the user. Use the OBP API Explorer to [check](https://training-explorer.openbankproject.com)

*   Q: It still doesn't work. Why?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this. Also you may like to [use this tutorial on OAuth](http://obp.sckhoo.com/)


#### API documentation

* See the [OBP API Explorer](https://training-explorer.openbankproject.com) to browse and test the API.


#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some simulated customer logins to test your App / OAuth flow (use the API Explorer to see which banks they relate to): 

  "users":[
    {
      "user_name":"Robert.Uk.01",
      "password":"X!53562b3e",
      "email":"robert.uk.01@x.y"
    },
    {
      "user_name":"Susan.Uk.01",
      "password":"X!64228fd0",
      "email":"susan.uk.01@x.y"
    },
    {
      "user_name":"Anil.Uk.01",
      "password":"X!ee45d6a9",
      "email":"anil.uk.01@x.y"
    },
    {
      "user_name":"Ellie.Uk.01",
      "password":"X!b74cc500",
      "email":"ellie.uk.01@x.y"
    },
    {
      "user_name":"Rosalie.Uk.01",
      "password":"X!d4ec1bd3",
      "email":"rosalie.uk.01@x.y"
    },
    {
      "user_name":"Chris.Uk.01",
      "password":"X!13e3720a",
      "email":"chris.uk.01@x.y"
    },
    {
      "user_name":"Dennis.Uk.01",
      "password":"X!10681dad",
      "email":"dennis.uk.01@x.y"
    },
    {
      "user_name":"Jane.Uk.01",
      "password":"X!2deecf3b",
      "email":"jane.uk.01@x.y"
    },
    {
      "user_name":"Emma.Uk.01",
      "password":"X!fce9f1f2",
      "email":"emma.uk.01@x.y"
    },
    {
      "user_name":"Sebastien.Uk.01",
      "password":"X!8a3f27df",
      "email":"sebastien.uk.01@x.y"
    },
    {
      "user_name":"Wim.Uk.01",
      "password":"X!79104dd9",
      "email":"wim.uk.01@x.y"
    },
    {
      "user_name":"Simon.Uk.01",
      "password":"X!eb8ccd1c",
      "email":"simon.uk.01@x.y"
    },
    {
      "user_name":"Jean-paul.Uk.01",
      "password":"X!f4240f61",
      "email":"jean-paul.uk.01@x.y"
    },
    {
      "user_name":"Elise.Uk.01",
      "password":"X!a0f04e17",
      "email":"elise.uk.01@x.y"
    },
    {
      "user_name":"Eleanor.Uk.01",
      "password":"X!7d1daaa4",
      "email":"eleanor.uk.01@x.y"
    },
    {
      "user_name":"Robert.Strings.01",
      "password":"X!847e5e65",
      "email":"robert.strings.01@x.y"
    },
    {
      "user_name":"Susan.Strings.01",
      "password":"X!3a311aa1",
      "email":"susan.strings.01@x.y"
    },
    {
      "user_name":"Anil.Strings.01",
      "password":"X!8c517b43",
      "email":"anil.strings.01@x.y"
    },
    {
      "user_name":"Ellie.Strings.01",
      "password":"X!b16e572c",
      "email":"ellie.strings.01@x.y"
    },
    {
      "user_name":"Rosalie.Strings.01",
      "password":"X!add06d74",
      "email":"rosalie.strings.01@x.y"
    },
    {
      "user_name":"Chris.Strings.01",
      "password":"X!544be65b",
      "email":"chris.strings.01@x.y"
    },
    {
      "user_name":"Dennis.Strings.01",
      "password":"X!f47c53f8",
      "email":"dennis.strings.01@x.y"
    },
    {
      "user_name":"Jane.Strings.01",
      "password":"X!e72fbf9c",
      "email":"jane.strings.01@x.y"
    },
    {
      "user_name":"Emma.Strings.01",
      "password":"X!67c82fd8",
      "email":"emma.strings.01@x.y"
    },
    {
      "user_name":"Sebastien.Strings.01",
      "password":"X!94e99ed5",
      "email":"sebastien.strings.01@x.y"
    },
    {
      "user_name":"Wim.Strings.01",
      "password":"X!70817a20",
      "email":"wim.strings.01@x.y"
    },
    {
      "user_name":"Simon.Strings.01",
      "password":"X!cc991dd0",
      "email":"simon.strings.01@x.y"
    },
    {
      "user_name":"Jean-paul.Strings.01",
      "password":"X!7682fa62",
      "email":"jean-paul.strings.01@x.y"
    },
    {
      "user_name":"Elise.Strings.01",
      "password":"X!1966a4e9",
      "email":"elise.strings.01@x.y"
    },
    {
      "user_name":"Eleanor.Strings.01",
      "password":"X!a5a12389",
      "email":"eleanor.strings.01@x.y"
    }
  ],


---
**NOTE**

It works with almost all markdown flavours (the below blank line matters).

---
To get different logins just for you / your team please ask a member of the Open Bank Project team. 

You can use this [application](https://training-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/passwords).

#### Questions / Contact?


* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**

    Slack: [openbankproject.slack.com/](https://openbankproject.slack.com/) Please email or tweet us for access

 



