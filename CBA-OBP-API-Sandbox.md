#### Hello!

This is a special page for the **CBA** OBP API sandbox.

#### TL;DR 

Go here: [CBA](https://cba.openbankproject.com/)   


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
You will need to register your application [here](https://cba.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***cba.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 3.0.0](https://cba-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:


    {
            "user_name":"Robert.Uk.01",
            "password":"X!d1edcafd",
            "email":"robert.uk.01@x.y"
          },{
            "user_name":"Susan.Uk.01",
            "password":"X!90e4e3e4",
            "email":"susan.uk.01@x.y"
          },{
            "user_name":"Anil.Uk.01",
            "password":"X!eb06b005",
            "email":"anil.uk.01@x.y"
          },{
            "user_name":"Ellie.Uk.01",
            "password":"X!5bc94405",
            "email":"ellie.uk.01@x.y"
          },{
            "user_name":"Rosalie.Uk.01",
            "password":"X!039941de",
            "email":"rosalie.uk.01@x.y"
          },{
            "user_name":"Chris.Uk.01",
            "password":"X!bb4efa3d",
            "email":"chris.uk.01@x.y"
          },{
            "user_name":"Dennis.Uk.01",
            "password":"X!098915cd",
            "email":"dennis.uk.01@x.y"
          },{
            "user_name":"Jane.Uk.01",
            "password":"X!6170b37b",
            "email":"jane.uk.01@x.y"
          },{
            "user_name":"Emma.Uk.01",
            "password":"X!be934fa8",
            "email":"emma.uk.01@x.y"
          },{
            "user_name":"Sebastien.Uk.01",
            "password":"X!aaff1977",
            "email":"sebastien.uk.01@x.y"
          },{
            "user_name":"Wim.Uk.01",
            "password":"X!f1c93c21",
            "email":"wim.uk.01@x.y"
          },{
            "user_name":"Simon.Uk.01",
            "password":"X!3c72bf6d",
            "email":"simon.uk.01@x.y"
          },{
            "user_name":"Jean-paul.Uk.01",
            "password":"X!d6651d7c",
            "email":"jean-paul.uk.01@x.y"
          },{
            "user_name":"Elise.Uk.01",
            "password":"X!50e27049",
            "email":"elise.uk.01@x.y"
          },{
            "user_name":"Eleanor.Uk.01",
            "password":"X!c755f3f1",
            "email":"eleanor.uk.01@x.y"
          },{
            "user_name":"Robert.Cbas.01",
            "password":"X!e55cba66",
            "email":"robert.cbas.01@x.y"
          },{
            "user_name":"Susan.Cbas.01",
            "password":"X!73362592",
            "email":"susan.cbas.01@x.y"
          },{
            "user_name":"Anil.Cbas.01",
            "password":"X!67cb7644",
            "email":"anil.cbas.01@x.y"
          },{
            "user_name":"Ellie.Cbas.01",
            "password":"X!b35f3570",
            "email":"ellie.cbas.01@x.y"
          },{
            "user_name":"Rosalie.Cbas.01",
            "password":"X!653d34e5",
            "email":"rosalie.cbas.01@x.y"
          },{
            "user_name":"Chris.Cbas.01",
            "password":"X!d848dd51",
            "email":"chris.cbas.01@x.y"
          },{
            "user_name":"Dennis.Cbas.01",
            "password":"X!2d168907",
            "email":"dennis.cbas.01@x.y"
          },{
            "user_name":"Jane.Cbas.01",
            "password":"X!7764638d",
            "email":"jane.cbas.01@x.y"
          },{
            "user_name":"Emma.Cbas.01",
            "password":"X!4336ba8c",
            "email":"emma.cbas.01@x.y"
          },{
            "user_name":"Sebastien.Cbas.01",
            "password":"X!97393b5c",
            "email":"sebastien.cbas.01@x.y"
          },{
            "user_name":"Wim.Cbas.01",
            "password":"X!f71fb0d3",
            "email":"wim.cbas.01@x.y"
          },{
            "user_name":"Simon.Cbas.01",
            "password":"X!bbb92039",
            "email":"simon.cbas.01@x.y"
          },{
            "user_name":"Jean-paul.Cbas.01",
            "password":"X!dc625bb4",
            "email":"jean-paul.cbas.01@x.y"
          },{
            "user_name":"Elise.Cbas.01",
            "password":"X!c03eb2e5",
            "email":"elise.cbas.01@x.y"
          },{
            "user_name":"Eleanor.Cbas.01",
            "password":"X!97b63f00",
            "email":"eleanor.cbas.01@x.y"
          },{
            "user_name":"Robert.Cbam.01",
            "password":"X!fd795ad9",
            "email":"robert.cbam.01@x.y"
          },{
            "user_name":"Susan.Cbam.01",
            "password":"X!dbe12d34",
            "email":"susan.cbam.01@x.y"
          },{
            "user_name":"Anil.Cbam.01",
            "password":"X!605a5d6f",
            "email":"anil.cbam.01@x.y"
          },{
            "user_name":"Ellie.Cbam.01",
            "password":"X!9e8de950",
            "email":"ellie.cbam.01@x.y"
          },{
            "user_name":"Rosalie.Cbam.01",
            "password":"X!e0cde3d9",
            "email":"rosalie.cbam.01@x.y"
          },{
            "user_name":"Chris.Cbam.01",
            "password":"X!64e86619",
            "email":"chris.cbam.01@x.y"
          },{
            "user_name":"Dennis.Cbam.01",
            "password":"X!63622d0a",
            "email":"dennis.cbam.01@x.y"
          },{
            "user_name":"Jane.Cbam.01",
            "password":"X!23bbe1a2",
            "email":"jane.cbam.01@x.y"
          },{
            "user_name":"Emma.Cbam.01",
            "password":"X!b6184042",
            "email":"emma.cbam.01@x.y"
          },{
            "user_name":"Sebastien.Cbam.01",
            "password":"X!4394740d",
            "email":"sebastien.cbam.01@x.y"
          },{
            "user_name":"Wim.Cbam.01",
            "password":"X!019c504a",
            "email":"wim.cbam.01@x.y"
          },{
            "user_name":"Simon.Cbam.01",
            "password":"X!389a1f76",
            "email":"simon.cbam.01@x.y"
          },{
            "user_name":"Jean-paul.Cbam.01",
            "password":"X!10c77e97",
            "email":"jean-paul.cbam.01@x.y"
          },{
            "user_name":"Elise.Cbam.01",
            "password":"X!0738087e",
            "email":"elise.cbam.01@x.y"
          },{
            "user_name":"Eleanor.Cbam.01",
            "password":"X!70f60c2e",
            "email":"eleanor.cbam.01@x.y"
          }


Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://cba-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).


#### REST client examples (Curl format)


#### Direct Login Citizens Bank Robert
curl -X "POST" "https://cba.openbankproject.com/my/logins/direct" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin username="Robert.Us.44",   password="X!252b3849",  consumer_key="rguxbfjoynfmydwt3553dtwf0mcxdkeyzrmadd0q"' \
     -H 'Content-Type: application/json'


#### Get Accounts Citizens Bank
curl "https://cba.openbankproject.com/obp/v3.0.0/my/accounts" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### Create Transation Request Citizens Bank
curl -X "POST" "https://cba.openbankproject.com/obp/v3.0.0/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/owner/transaction-request-types/SANDBOX_TAN/transaction-requests" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json' \
     -d $'{
  "value": {
    "currency": "USD",
    "amount": "21"
  },
  "to": {
    "bank_id": "cb.44.us.cb",
    "account_id": "fffa4d8c-29b0-49d0-adde-1c63680865be"
  },
  "description": "Small Beer"
}'

#### Get Transactions Citizens Bank
curl "https://cba.openbankproject.com/obp/v2.1.0/my/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/transactions" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its cba.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://cba.openbankproject.com/obp/v3.0.0
    200 OK

    https://cba.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://cba.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://cba.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://cba.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au
    200 OK

    https://cba.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
        
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)