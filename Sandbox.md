#### Hello!

Welcome. This page is about the **General** OBP API sandbox.

Short link to this page: http://bit.ly/obpsb

#### TL;DR

Useful links and minimal instructions:

1) The OBP API:

https://apisandbox.openbankproject.com/

2) The API Explorer:

https://apiexplorersandbox.openbankproject.com

3) Example data on Social Finance (An App to browse the transactions, edit counterparties etc.):

https://sofisandbox.openbankproject.com/

Login with the credentials below or more examples below
 
    username / password : robert.uk.29@example.com / d9c663

4) The stable and draft APIs endpoints:

https://apisandbox.openbankproject.com/obp/v1.4.0

https://apisandbox.openbankproject.com/obp/v2.0.0

5) Questions:

Join our slack channel via this link: http://bit.ly/obpslack1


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
[https://apisandbox.openbankproject.com/obp/v1.4.0](https://apisandbox.openbankproject.com/obp/v1.4.0)

#### API Explorer:
Use the [OBP API Explorer](https://apiexplorersandbox.openbankproject.com) to browse and test the API.



#### This OBP instance contains simulated test accounts for test banks: 
* [Bank X](https://apiexplorersandbox.openbankproject.com/?bank_id=obp-bankx-n)
* [Bank Y](https://apiexplorersandbox.openbankproject.com/?bank_id=obp-banky-n) 

#### Public Data
Some sandbox data has a public view available, which does not require OAuth to access. For example, here is a list of transactions: 
https://apisandbox.openbankproject.com/obp/v1.2.1/banks/rbs/accounts/savings-kids-john/public/transactions


#### Important Note to Developers:
In order to build and test your Apps, you will use **two** different logins:

* 1) Your developer login to get your API keys (see Application registration below)
* 2) One or more simulated customer logins to access transaction data etc. (See customer logins below)


#### Application registration 
Please register your application [here](https://apisandbox.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** authentication.


#### OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Make sure you use the correct domain in all calls i.e. for this sandbox use: **apisandbox.openbankproject.com** !

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: rbs...  ?

    A: No, its apisandbox.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://apisandbox.openbankproject.com/obp/v1.4.0
    200 OK

    https://apisandbox.openbankproject.com/obp/v1.4.0/
    404 Not Found

    https://apisandbox.openbankproject.com/obp/v1.4.0/banks
    200 OK

    https://apisandbox.openbankproject.com/obp/v1.4.0/banks/
    200 OK {"error":"error"}

    https://apisandbox.openbankproject.com/obp/v1.4.0/banks/rbs-rbs-c
    200 OK

    https://apisandbox.openbankproject.com/obp/v1.4.0/banks/rbs-rbs-c/
    404 Not Found

*   Q: I'm getting 404s when POSTing

    A: Check you have the correct JSON body, headers and encoding. If in doubt, see an example [here](https://github.com/OpenBankProject/Hello-OBP-OAuth1.0a-Python/blob/master/hello_payments.py) 

*   Q: Why am I not seeing any data for the test user?

    A: Make sure you are using the correct bank_id/account_id for the user. Use the OBP API Explorer to [check](https://sofisandbox.openbankproject.com/api-explorer)

*   Q: It still doesn't work. Why?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this. Also you may like to [use this tutorial on OAuth](http://obp.sckhoo.com/)


#### API documentation

* See the [OBP API Explorer](https://sofisandbox.openbankproject.com/api-explorer) to browse and test the API.


#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some simulated customer logins to test your App / OAuth flow (use the API Explorer to see which banks they relate to): 

    {
        "email":"robert.uk.29@example.com",
        "password":"d9c663",
        "user_name":"robert.uk.29@example.com"
      },{
        "email":"susan.uk.29@example.com",
        "password":"2b78e8",
        "user_name":"susan.uk.29@example.com"
      },{
        "email":"anil.uk.29@example.com",
        "password":"588848",
        "user_name":"anil.uk.29@example.com"
      },{
        "email":"ellie.uk.29@example.com",
        "password":"a81594",
        "user_name":"ellie.uk.29@example.com"
      },{
        "email":"robin.fr.29@example.com",
        "password":"c42142",
        "user_name":"robin.fr.29@example.com"
      },{
        "email":"suzanne.fr.29@example.com",
        "password":"a4f9af",
        "user_name":"suzanne.fr.29@example.com"
      },{
        "email":"nathan.fr.29@example.com",
        "password":"bde179",
        "user_name":"nathan.fr.29@example.com"
      },{
        "email":"elise.fr.29@example.com",
        "password":"79a0cb",
        "user_name":"elise.fr.29@example.com"
      },{
        "email":"roberto.it.29@example.com",
        "password":"6a463a",
        "user_name":"roberto.it.29@example.com"
      },{
        "email":"susanna.it.29@example.com",
        "password":"57a19b",
        "user_name":"susanna.it.29@example.com"
      },{
        "email":"alfio.it.29@example.com",
        "password":"69e8d6",
        "user_name":"alfio.it.29@example.com"
      },{
        "email":"elisa.it.29@example.com",
        "password":"14adc9",
        "user_name":"elisa.it.29@example.com"
      },{
        "email":"rob.us.29@example.com",
        "password":"a50eda",
        "user_name":"rob.us.29@example.com"
      },{
        "email":"sue.us.29@example.com",
        "password":"e1788f",
        "user_name":"sue.us.29@example.com"
      },{
        "email":"alf.us.29@example.com",
        "password":"9122a1",
        "user_name":"alf.us.29@example.com"
      },{
        "email":"emily.us.29@example.com",
        "password":"4984b4",
        "user_name":"emily.us.29@example.com"
      },{
        "email":"roby.tr.29@example.com",
        "password":"7deb47",
        "user_name":"roby.tr.29@example.com"
      },{
        "email":"suzan.tr.29@example.com",
        "password":"5f68f1",
        "user_name":"suzan.tr.29@example.com"
      },{
        "email":"asil.tr.29@example.com",
        "password":"af2d2b",
        "user_name":"asil.tr.29@example.com"
      },{
        "email":"ela.tr.29@example.com",
        "password":"09cf2b",
        "user_name":"ela.tr.29@example.com"
      },{
        "email":"robert.be.29@example.com",
        "password":"00f680",
        "user_name":"robert.be.29@example.com"
      },{
        "email":"susan.be.29@example.com",
        "password":"f46941",
        "user_name":"susan.be.29@example.com"
      },{
        "email":"anil.be.29@example.com",
        "password":"9404f4",
        "user_name":"anil.be.29@example.com"
      },{
        "email":"ellie.be.29@example.com",
        "password":"58e2a9",
        "user_name":"ellie.be.29@example.com"
      },{
        "email":"robert.de.29@example.com",
        "password":"ab4a83",
        "user_name":"robert.de.29@example.com"
      },{
        "email":"susan.de.29@example.com",
        "password":"432da0",
        "user_name":"susan.de.29@example.com"
      },{
        "email":"anil.de.29@example.com",
        "password":"adfa28",
        "user_name":"anil.de.29@example.com"
      },{
        "email":"ellie.de.29@example.com",
        "password":"2efb1f",
        "user_name":"ellie.de.29@example.com"
      },{
        "email":"jaakko.fi.29@example.com",
        "password":"8132cf",
        "user_name":"jaakko.fi.29@example.com"
      },{
        "email":"helmi.fi.29@example.com",
        "password":"9f5cc8",
        "user_name":"helmi.fi.29@example.com"
      },{
        "email":"timo.fi.29@example.com",
        "password":"6addcd",
        "user_name":"timo.fi.29@example.com"
      },{
        "email":"katja.fi.29@example.com",
        "password":"ca0317",
        "user_name":"katja.fi.29@example.com"
      }

Users on INV Bank:

        {
            "user_name":"Robert.Uk.01",
            "password":"X!6acaf26f",
            "email":"robert.uk.01@x.y"
          },{
            "user_name":"Susan.Uk.01",
            "password":"X!a1bd94d9",
            "email":"susan.uk.01@x.y"
          },{
            "user_name":"Anil.Uk.01",
            "password":"X!5ca8537e",
            "email":"anil.uk.01@x.y"
          },{
            "user_name":"Ellie.Uk.01",
            "password":"X!9c761218",
            "email":"ellie.uk.01@x.y"
          },{
            "user_name":"Rosalie.Uk.01",
            "password":"X!17cd72ac",
            "email":"rosalie.uk.01@x.y"
          },{
            "user_name":"Chris.Uk.01",
            "password":"X!f0ccaafa",
            "email":"chris.uk.01@x.y"
          },{
            "user_name":"Dennis.Uk.01",
            "password":"X!dd43a5b7",
            "email":"dennis.uk.01@x.y"
          },{
            "user_name":"Jane.Uk.01",
            "password":"X!2b34edf3",
            "email":"jane.uk.01@x.y"
          },{
            "user_name":"Emma.Uk.01",
            "password":"X!e5e4adf6",
            "email":"emma.uk.01@x.y"
          },{
            "user_name":"Sebastien.Uk.01",
            "password":"X!7af4cefa",
            "email":"sebastien.uk.01@x.y"
          },{
            "user_name":"Wim.Uk.01",
            "password":"X!6d580c69",
            "email":"wim.uk.01@x.y"
          },{
            "user_name":"Simon.Uk.01",
            "password":"X!40a9ba1e",
            "email":"simon.uk.01@x.y"
          },{
            "user_name":"Jean-paul.Uk.01",
            "password":"X!8b46e410",
            "email":"jean-paul.uk.01@x.y"
          },{
            "user_name":"Elise.Uk.01",
            "password":"X!e1d1f443",
            "email":"elise.uk.01@x.y"
          },{
            "user_name":"Eleanor.Uk.01",
            "password":"X!da77ee0b",
            "email":"eleanor.uk.01@x.y"
          },{
            "user_name":"Robert.Us.01",
            "password":"X!39670561",
            "email":"robert.us.01@x.y"
          },{
            "user_name":"Susan.Us.01",
            "password":"X!ba645904",
            "email":"susan.us.01@x.y"
          },{
            "user_name":"Anil.Us.01",
            "password":"X!5ffe4dea",
            "email":"anil.us.01@x.y"
          },{
            "user_name":"Ellie.Us.01",
            "password":"X!df12720c",
            "email":"ellie.us.01@x.y"
          },{
            "user_name":"Rosalie.Us.01",
            "password":"X!df05a6b9",
            "email":"rosalie.us.01@x.y"
          },{
            "user_name":"Chris.Us.01",
            "password":"X!f55b78d5",
            "email":"chris.us.01@x.y"
          },{
            "user_name":"Dennis.Us.01",
            "password":"X!8251c34b",
            "email":"dennis.us.01@x.y"
          },{
            "user_name":"Jane.Us.01",
            "password":"X!d62206f7",
            "email":"jane.us.01@x.y"
          },{
            "user_name":"Emma.Us.01",
            "password":"X!f40ef1b4",
            "email":"emma.us.01@x.y"
          },{
            "user_name":"Sebastien.Us.01",
            "password":"X!3c3846fe",
            "email":"sebastien.us.01@x.y"
          },{
            "user_name":"Wim.Us.01",
            "password":"X!8d18b93b",
            "email":"wim.us.01@x.y"
          },{
            "user_name":"Simon.Us.01",
            "password":"X!113c5732",
            "email":"simon.us.01@x.y"
          },{
            "user_name":"Jean-paul.Us.01",
            "password":"X!097b6a9a",
            "email":"jean-paul.us.01@x.y"
          },{
            "user_name":"Elise.Us.01",
            "password":"X!dbdfc939",
            "email":"elise.us.01@x.y"
          },{
            "user_name":"Eleanor.Us.01",
            "password":"X!3abbc8c2",
            "email":"eleanor.us.01@x.y"
          }

---
**NOTE**

It works with almost all markdown flavours (the below blank line matters).

---
To get different logins just for you / your team please ask a member of the Open Bank Project team. 

You can use this [application](https://sofisandbox.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/passwords).

#### Questions / Contact?


* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**

    Slack: [openbankproject.slack.com/](https://openbankproject.slack.com/) Please email or tweet us for access

 



