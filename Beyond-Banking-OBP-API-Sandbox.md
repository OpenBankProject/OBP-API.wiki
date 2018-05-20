#### Hello!

This is a special page for the **Beyond Banking** OBP API sandbox.

#### TL;DR 

Go here: [Beyond Banking](https://beyondbanking.openbankproject.com/)   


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
You will need to register your application [here](https://beyondbanking.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://beyondbanking-explorer.openbankproject.com/glossary#Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***beyondbanking.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 3.0.0](https://beyondbanking-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

Developers can use the following logins to get access to dummy customer accounts and transactions.

      {
        "user_name":"Robert.Nl.02",
        "password":"X!e2517527",
        "email":"robert.nl.02@x.y"
      },{
        "user_name":"Susan.Nl.02",
        "password":"X!01c4f48d",
        "email":"susan.nl.02@x.y"
      },{
        "user_name":"Anil.Nl.02",
        "password":"X!0da6d433",
        "email":"anil.nl.02@x.y"
      },{
        "user_name":"Ellie.Nl.02",
        "password":"X!f981a753",
        "email":"ellie.nl.02@x.y"
      },{
        "user_name":"Rosalie.Nl.02",
        "password":"X!59d2ed79",
        "email":"rosalie.nl.02@x.y"
      },{
        "user_name":"Chris.Nl.02",
        "password":"X!1cf668b2",
        "email":"chris.nl.02@x.y"
      },{
        "user_name":"Dennis.Nl.02",
        "password":"X!75434b0a",
        "email":"dennis.nl.02@x.y"
      },{
        "user_name":"Jane.Nl.02",
        "password":"X!ae8f876e",
        "email":"jane.nl.02@x.y"
      },{
        "user_name":"Emma.Nl.02",
        "password":"X!8c021def",
        "email":"emma.nl.02@x.y"
      },{
        "user_name":"Sebastien.Nl.02",
        "password":"X!348016a3",
        "email":"sebastien.nl.02@x.y"
      },{
        "user_name":"Wim.Nl.02",
        "password":"X!5d343ab6",
        "email":"wim.nl.02@x.y"
      },{
        "user_name":"Simon.Nl.02",
        "password":"X!786cb3ca",
        "email":"simon.nl.02@x.y"
      },{
        "user_name":"Jean-paul.Nl.02",
        "password":"X!763dba62",
        "email":"jean-paul.nl.02@x.y"
      },{
        "user_name":"Elise.Nl.02",
        "password":"X!42354e9e",
        "email":"elise.nl.02@x.y"
      },{
        "user_name":"Eleanor.Nl.02",
        "password":"X!2a7e238e",
        "email":"eleanor.nl.02@x.y"
      },{
        "user_name":"Robert.Nlbb.02",
        "password":"X!909620bc",
        "email":"robert.nlbb.02@x.y"
      },{
        "user_name":"Susan.Nlbb.02",
        "password":"X!57065fe2",
        "email":"susan.nlbb.02@x.y"
      },{
        "user_name":"Anil.Nlbb.02",
        "password":"X!e36a804d",
        "email":"anil.nlbb.02@x.y"
      },{
        "user_name":"Ellie.Nlbb.02",
        "password":"X!22b65207",
        "email":"ellie.nlbb.02@x.y"
      },{
        "user_name":"Rosalie.Nlbb.02",
        "password":"X!03a51a75",
        "email":"rosalie.nlbb.02@x.y"
      },{
        "user_name":"Chris.Nlbb.02",
        "password":"X!75ba41e7",
        "email":"chris.nlbb.02@x.y"
      },{
        "user_name":"Dennis.Nlbb.02",
        "password":"X!013543e5",
        "email":"dennis.nlbb.02@x.y"
      },{
        "user_name":"Jane.Nlbb.02",
        "password":"X!e11e2ac4",
        "email":"jane.nlbb.02@x.y"
      },{
        "user_name":"Emma.Nlbb.02",
        "password":"X!2001ed17",
        "email":"emma.nlbb.02@x.y"
      },{
        "user_name":"Sebastien.Nlbb.02",
        "password":"X!4f5b0083",
        "email":"sebastien.nlbb.02@x.y"
      },{
        "user_name":"Wim.Nlbb.02",
        "password":"X!33ac2c9d",
        "email":"wim.nlbb.02@x.y"
      },{
        "user_name":"Simon.Nlbb.02",
        "password":"X!9080d406",
        "email":"simon.nlbb.02@x.y"
      },{
        "user_name":"Jean-paul.Nlbb.02",
        "password":"X!939261b7",
        "email":"jean-paul.nlbb.02@x.y"
      },{
        "user_name":"Elise.Nlbb.02",
        "password":"X!9dfb5244",
        "email":"elise.nlbb.02@x.y"
      },{
        "user_name":"Eleanor.Nlbb.02",
        "password":"X!3ba19567",
        "email":"eleanor.nlbb.02@x.y"
      }



Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://beyondbanking-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).


#### REST client examples (Curl format)


#### Direct Login beyondbanking Bank Robert
curl -X "POST" "https://beyondbanking.openbankproject.com/my/logins/direct" \
     -H 'Authorization: DirectLogin username="Robert.Us.44",   password="X!252b3849",  consumer_key="rguxbfjoynfmydwt3553dtwf0mcxdkeyzrmadd0q"' \
     -H 'Content-Type: application/json'


#### Get Accounts beyondbanking Bank
curl "https://beyondbanking.openbankproject.com/obp/v3.0.0/my/accounts" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### Create Transation Request beyondbanking Bank
curl -X "POST" "https://beyondbanking.openbankproject.com/obp/v3.0.0/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/owner/transaction-request-types/SANDBOX_TAN/transaction-requests" \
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

#### Get Transactions beyondbanking Bank
curl "https://beyondbanking.openbankproject.com/obp/v2.1.0/my/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/transactions" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its beyondbanking.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://beyondbanking.openbankproject.com/obp/v3.0.0
    200 OK

    https://beyondbanking.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://beyondbanking.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://beyondbanking.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://beyondbanking.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au
    200 OK

    https://beyondbanking.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
        
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)