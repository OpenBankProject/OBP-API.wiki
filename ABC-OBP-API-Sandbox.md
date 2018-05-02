#### Hello!

This is a special page for the **abc** OBP API sandbox.

#### TL;DR 

Go here: [abc](https://abc.openbankproject.com/)   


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
You will need to register your application [here](https://abc.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***abc.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 3.0.0](https://abc-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:


    {
            "user_name":"Robert.abcs.01",
            "password":"X!e55abc66",
            "email":"robert.abcs.01@x.y"
          },{
            "user_name":"Susan.abcs.01",
            "password":"X!73362592",
            "email":"susan.abcs.01@x.y"
          },{
            "user_name":"Anil.abcs.01",
            "password":"X!67cb7644",
            "email":"anil.abcs.01@x.y"
          },{
            "user_name":"Ellie.abcs.01",
            "password":"X!b35f3570",
            "email":"ellie.abcs.01@x.y"
          },{
            "user_name":"Rosalie.abcs.01",
            "password":"X!653d34e5",
            "email":"rosalie.abcs.01@x.y"
          },{
            "user_name":"Chris.abcs.01",
            "password":"X!d848dd51",
            "email":"chris.abcs.01@x.y"
          },{
            "user_name":"Dennis.abcs.01",
            "password":"X!2d168907",
            "email":"dennis.abcs.01@x.y"
          },{
            "user_name":"Jane.abcs.01",
            "password":"X!7764638d",
            "email":"jane.abcs.01@x.y"
          },{
            "user_name":"Emma.abcs.01",
            "password":"X!4336ba8c",
            "email":"emma.abcs.01@x.y"
          },{
            "user_name":"Sebastien.abcs.01",
            "password":"X!97393b5c",
            "email":"sebastien.abcs.01@x.y"
          },{
            "user_name":"Wim.abcs.01",
            "password":"X!f71fb0d3",
            "email":"wim.abcs.01@x.y"
          },{
            "user_name":"Simon.abcs.01",
            "password":"X!bbb92039",
            "email":"simon.abcs.01@x.y"
          },{
            "user_name":"Jean-paul.abcs.01",
            "password":"X!dc625bb4",
            "email":"jean-paul.abcs.01@x.y"
          },{
            "user_name":"Elise.abcs.01",
            "password":"X!c03eb2e5",
            "email":"elise.abcs.01@x.y"
          },{
            "user_name":"Eleanor.abcs.01",
            "password":"X!97b63f00",
            "email":"eleanor.abcs.01@x.y"
          }

Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://abc-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).


#### REST client examples (Curl format)


#### Direct Login Citizens Bank Robert
curl -X "POST" "https://abc.openbankproject.com/my/logins/direct" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin username="Robert.Us.44",   password="X!252b3849",  consumer_key="rguxbfjoynfmydwt3553dtwf0mcxdkeyzrmadd0q"' \
     -H 'Content-Type: application/json'


#### Get Accounts Citizens Bank
curl "https://abc.openbankproject.com/obp/v3.0.0/my/accounts" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### Create Transation Request Citizens Bank
curl -X "POST" "https://abc.openbankproject.com/obp/v3.0.0/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/owner/transaction-request-types/SANDBOX_TAN/transaction-requests" \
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
curl "https://abc.openbankproject.com/obp/v2.1.0/my/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/transactions" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its abc.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://abc.openbankproject.com/obp/v3.0.0
    200 OK

    https://abc.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://abc.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://abc.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://abc.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au
    200 OK

    https://abc.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
        
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)