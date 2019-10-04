#### Hello!

This is a special page for the **Citizens Bank** OBP API sandbox.

#### TL;DR 

Go here: [Citizens Bank](https://citizensbank.openbankproject.com/)   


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
You will need to register your application [here](https://citizensbank.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.

#### Anonymised Data Warehouse data:

**Please note: Access to the Anonymised Data Warehouse is restricted to the participants of the Internatational Hackathon**

1) **Logout** here https://citizensbank.openbankproject.com/

2) **Register** a username / password that will be used in your App to get access to the anonymised datawarehouse data. 

3) **Login** here as that user https://citizensbank-explorer.openbankproject.com/

4) **Get the user_id of this user** using the API / API Explorer https://citizensbank-explorer.openbankproject.com/?version=4.0.0&ignoredefcat=true#OBPv3_0_0-getCurrentUser

5) **Send us your Full Name, Project Name, email and the user_id(s) that should access this data** via Slack.

6) **Once we have granted you access we will notify you on Slack** 

7) **Now you can use the end point** documented at [Search Warehouse](https://citizensbank-explorer.openbankproject.com/#OBPv3_0_0-dataWarehouseSearch) 


#### Available indices in the warehouse:

* accounts (141013 records)
* transactions (1090845 records)
* customers (22046 records)
* transactionscredit (40947 records)


#### Individuals Using [OBP v4.0.0](https://citizensbank-explorer.openbankproject.com/#OBPv3_0_0-dataWarehouseSearch) 

* Get default 10 records: 

```
https://citizensbank.openbankproject.com/obp/v4.0.0/search/warehouse/accounts

{
    "query": {
        "match_all": {}
    }
}
```

* Get first 0 - 10000 records: 

```
https://citizensbank.openbankproject.com/obp/v4.0.0/search/warehouse/accounts

{
    "size": 10000,
    "from": 0,
    "query": {
        "match_all": {}
    }
}
```

* Get next from 10000 - 20000  records: 

```
https://citizensbank.openbankproject.com/obp/v4.0.0/search/warehouse/accounts

{
    "size": 10000,
    "from": 10000,
    "query": {
        "match_all": {}
    }
}
```


For more information about Elastic Search query syntax see 

https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax


#### Direct Login and OAuth

The recommended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***citizensbank.openbankproject.com*** !


#### API documentation

* For the latest version **(recommended)** [see 3.0.0](https://citizensbank-explorer.openbankproject.com/?version=3.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

#### Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:


          {
            "user_name":"Robert.Us.0201",
            "password":"X!e07c40cf",
            "email":"robert.us.0201@x.y"
          },
          {
            "user_name":"Susan.Us.0201",
            "password":"X!744b2d0a",
            "email":"susan.us.0201@x.y"
          },
          {
            "user_name":"Anil.Us.0201",
            "password":"X!dc2ebaf6",
            "email":"anil.us.0201@x.y"
          },
          {
            "user_name":"Ellie.Us.0201",
            "password":"X!e61237b8",
            "email":"ellie.us.0201@x.y"
          },
          {
            "user_name":"Rosalie.Us.0201",
            "password":"X!6f94ba71",
            "email":"rosalie.us.0201@x.y"
          },
          {
            "user_name":"Chris.Us.0201",
            "password":"X!9f49815c",
            "email":"chris.us.0201@x.y"
          },
          {
            "user_name":"Dennis.Us.0201",
            "password":"X!0169aac1",
            "email":"dennis.us.0201@x.y"
          },
          {
            "user_name":"Jane.Us.0201",
            "password":"X!f3df0b40",
            "email":"jane.us.0201@x.y"
          },
          {
            "user_name":"Emma.Us.0201",
            "password":"X!893554ed",
            "email":"emma.us.0201@x.y"
          },
          {
            "user_name":"Sebastien.Us.0201",
            "password":"X!8448ade4",
            "email":"sebastien.us.0201@x.y"
          },
          {
            "user_name":"Wim.Us.0201",
            "password":"X!9641f724",
            "email":"wim.us.0201@x.y"
          },
          {
            "user_name":"Simon.Us.0201",
            "password":"X!9983cbe5",
            "email":"simon.us.0201@x.y"
          },
          {
            "user_name":"Jean-paul.Us.0201",
            "password":"X!e46f14bf",
            "email":"jean-paul.us.0201@x.y"
          },
          {
            "user_name":"Elise.Us.0201",
            "password":"X!8735736f",
            "email":"elise.us.0201@x.y"
          },
          {
            "user_name":"Eleanor.Us.0201",
            "password":"X!d403bb10",
            "email":"eleanor.us.0201@x.y"
          },
          {
            "user_name":"Robert.Us.44",
            "password":"X!252b3849",
            "email":"robert.us.44@x.y"
          },{
            "user_name":"Susan.Us.44",
            "password":"X!28b651f8",
            "email":"susan.us.44@x.y"
          },{
            "user_name":"Anil.Us.44",
            "password":"X!aaa38f55",
            "email":"anil.us.44@x.y"
          },{
            "user_name":"Ellie.Us.44",
            "password":"X!0c896c15",
            "email":"ellie.us.44@x.y"
          }


Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://citizensbank-sofit.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### Power Users
The following are power user accounts on the sandbox which have the following entitlements

            {
                "username": "power.user.0",
                "password": "X!16a99a40",
                "email": "power0@tesobe.com"
            },
            {
                "username": "power.user.1",
                "password": "X!16a99a41",
                "email": "power1@tesobe.com"
            },
            {
                "username": "power.user.2",
                "password": "X!16a99a42",
                "email": "power2@tesobe.com"
            },
            {
                "username": "power.user.3",
                "password": "X!16a99a43",
                "email": "power3@tesobe.com"
            },
            {
                "username": "power.user.4",
                "password": "X!16a99a44",
                "email": "power4@tesobe.com"
            },
            {
                "username": "power.user.5",
                "password": "X!16a99a45",
                "email": "power5@tesobe.com"
            },
            {
                "username": "power.user.6",
                "password": "X!16a99a46",
                "email": "power6@tesobe.com"
            },
            {
                "username": "power.user.7",
                "password": "X!16a99a47",
                "email": "power7@tesobe.com"
            },
            {
                "username": "power.user.8",
                "password": "X!16a99a48",
                "email": "power8@tesobe.com"
            },
            {
                "username": "power.user.9",
                "password": "X!16a99a49",
                "email": "power9@tesobe.com"
            }



#### REST client examples (Curl format)


#### Direct Login Citizens Bank Robert
curl -X "POST" "https://citizensbank.openbankproject.com/my/logins/direct" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin username="Robert.Us.44",   password="X!252b3849",  consumer_key="rguxbfjoynfmydwt3553dtwf0mcxdkeyzrmadd0q"' \
     -H 'Content-Type: application/json'


#### Get Accounts Citizens Bank
curl "https://citizensbank.openbankproject.com/obp/v3.0.0/my/accounts" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### Create Transation Request Citizens Bank
curl -X "POST" "https://citizensbank.openbankproject.com/obp/v3.0.0/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/owner/transaction-request-types/SANDBOX_TAN/transaction-requests" \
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
curl "https://citizensbank.openbankproject.com/obp/v2.1.0/my/banks/cb.44.us.cb/accounts/b73579ec-a6d0-4c68-9442-f25f65ab4700/transactions" \
     -H 'Cookie: JSESSIONID=17ndfpl0wl8eu564gy3a2i6yb' \
     -H 'Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.tsQ4uvy9nrNGVUnbSuS_FxSdEObcY-LDYgvGlrgCMxg"' \
     -H 'Content-Type: application/json'


#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its citizensbank.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://citizensbank.openbankproject.com/obp/v3.0.0
    200 OK

    https://citizensbank.openbankproject.com/obp/v3.0.0/
    404 Not Found

    https://citizensbank.openbankproject.com/obp/v3.0.0/banks
    200 OK

    https://citizensbank.openbankproject.com/obp/v3.0.0/banks/
    400 Not Found {"error":"OBP-30001: Bank not found. Please specify a valid value for BANK_ID."}

    https://citizensbank.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au
    200 OK

    https://citizensbank.openbankproject.com/obp/v3.0.0/banks/bop.01.com.au/
    404 Not Found

*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)




#### Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
        
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/)