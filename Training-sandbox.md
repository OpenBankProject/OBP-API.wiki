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
      "user_name":"Robert.Uk.31",
      "password":"X!aac50c82",
      "email":"robert.uk.31@x.y"
    },
    {
      "user_name":"Susan.Uk.31",
      "password":"X!7e6dad25",
      "email":"susan.uk.31@x.y"
    },
    {
      "user_name":"Anil.Uk.31",
      "password":"X!39d22719",
      "email":"anil.uk.31@x.y"
    },
    {
      "user_name":"Ellie.Uk.31",
      "password":"X!7bb847a1",
      "email":"ellie.uk.31@x.y"
    },
    {
      "user_name":"Rosalie.Uk.31",
      "password":"X!e54d4a7c",
      "email":"rosalie.uk.31@x.y"
    },
    {
      "user_name":"Chris.Uk.31",
      "password":"X!d01ad69c",
      "email":"chris.uk.31@x.y"
    },
    {
      "user_name":"Dennis.Uk.31",
      "password":"X!6ddc1597",
      "email":"dennis.uk.31@x.y"
    },
    {
      "user_name":"Jane.Uk.31",
      "password":"X!a0df199b",
      "email":"jane.uk.31@x.y"
    },
    {
      "user_name":"Emma.Uk.31",
      "password":"X!79226cd1",
      "email":"emma.uk.31@x.y"
    },
    {
      "user_name":"Sebastien.Uk.31",
      "password":"X!22273adb",
      "email":"sebastien.uk.31@x.y"
    },
    {
      "user_name":"Wim.Uk.31",
      "password":"X!d0e20fe8",
      "email":"wim.uk.31@x.y"
    },
    {
      "user_name":"Simon.Uk.31",
      "password":"X!8fe3e4c5",
      "email":"simon.uk.31@x.y"
    },
    {
      "user_name":"Jean-paul.Uk.31",
      "password":"X!82f8ba03",
      "email":"jean-paul.uk.31@x.y"
    },
    {
      "user_name":"Elise.Uk.31",
      "password":"X!470aca09",
      "email":"elise.uk.31@x.y"
    },
    {
      "user_name":"Eleanor.Uk.31",
      "password":"X!edf42b65",
      "email":"eleanor.uk.31@x.y"
    },
    {
      "user_name":"Robert.Strings.31",
      "password":"X!31a54602",
      "email":"robert.strings.31@x.y"
    },
    {
      "user_name":"Susan.Strings.31",
      "password":"X!a5da3d3b",
      "email":"susan.strings.31@x.y"
    },
    {
      "user_name":"Anil.Strings.31",
      "password":"X!78c0aa4b",
      "email":"anil.strings.31@x.y"
    },
    {
      "user_name":"Ellie.Strings.31",
      "password":"X!abc13ff0",
      "email":"ellie.strings.31@x.y"
    },
    {
      "user_name":"Rosalie.Strings.31",
      "password":"X!9485e47d",
      "email":"rosalie.strings.31@x.y"
    },
    {
      "user_name":"Chris.Strings.31",
      "password":"X!52a6da0a",
      "email":"chris.strings.31@x.y"
    },
    {
      "user_name":"Dennis.Strings.31",
      "password":"X!4759294e",
      "email":"dennis.strings.31@x.y"
    },
    {
      "user_name":"Jane.Strings.31",
      "password":"X!8ad369bc",
      "email":"jane.strings.31@x.y"
    },
    {
      "user_name":"Emma.Strings.31",
      "password":"X!3667b029",
      "email":"emma.strings.31@x.y"
    },
    {
      "user_name":"Sebastien.Strings.31",
      "password":"X!211936fb",
      "email":"sebastien.strings.31@x.y"
    },
    {
      "user_name":"Wim.Strings.31",
      "password":"X!238d23f0",
      "email":"wim.strings.31@x.y"
    },
    {
      "user_name":"Simon.Strings.31",
      "password":"X!6809a7ad",
      "email":"simon.strings.31@x.y"
    },
    {
      "user_name":"Jean-paul.Strings.31",
      "password":"X!395192c8",
      "email":"jean-paul.strings.31@x.y"
    },
    {
      "user_name":"Elise.Strings.31",
      "password":"X!9529a100",
      "email":"elise.strings.31@x.y"
    },
    {
      "user_name":"Eleanor.Strings.31",
      "password":"X!7a41191a",
      "email":"eleanor.strings.31@x.y"
    },
    {
      "user_name":"Robert.De.31",
      "password":"X!80fcfbd7",
      "email":"robert.de.31@x.y"
    },
    {
      "user_name":"Susan.De.31",
      "password":"X!fae8c3b3",
      "email":"susan.de.31@x.y"
    },
    {
      "user_name":"Anil.De.31",
      "password":"X!e9694343",
      "email":"anil.de.31@x.y"
    },
    {
      "user_name":"Ellie.De.31",
      "password":"X!67c7dc80",
      "email":"ellie.de.31@x.y"
    },
    {
      "user_name":"Rosalie.De.31",
      "password":"X!c0fb8b6f",
      "email":"rosalie.de.31@x.y"
    },
    {
      "user_name":"Chris.De.31",
      "password":"X!c2eee6d2",
      "email":"chris.de.31@x.y"
    },
    {
      "user_name":"Dennis.De.31",
      "password":"X!736ead0e",
      "email":"dennis.de.31@x.y"
    },
    {
      "user_name":"Jane.De.31",
      "password":"X!c022e848",
      "email":"jane.de.31@x.y"
    },
    {
      "user_name":"Emma.De.31",
      "password":"X!7a0d011b",
      "email":"emma.de.31@x.y"
    },
    {
      "user_name":"Sebastien.De.31",
      "password":"X!826611bc",
      "email":"sebastien.de.31@x.y"
    },
    {
      "user_name":"Wim.De.31",
      "password":"X!8a41de86",
      "email":"wim.de.31@x.y"
    },
    {
      "user_name":"Simon.De.31",
      "password":"X!c8a49a67",
      "email":"simon.de.31@x.y"
    },
    {
      "user_name":"Jean-paul.De.31",
      "password":"X!ad747e2b",
      "email":"jean-paul.de.31@x.y"
    },
    {
      "user_name":"Elise.De.31",
      "password":"X!9d195cdd",
      "email":"elise.de.31@x.y"
    },
    {
      "user_name":"Eleanor.De.31",
      "password":"X!c0b4fc22",
      "email":"eleanor.de.31@x.y"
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

 



