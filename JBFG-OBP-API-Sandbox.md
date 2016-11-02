####Hello!

This is a special page for the **JBFG** OBP API sandbox.

####TL;DR 

Go here: [JBFG OBP API Sandbox](https://jbfg.openbankproject.com/)   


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

####Application registration 
You will need to register your application [here](https://jbfg.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring OAuth or Direct Login authentication.


####Direct Login and OAuth

The recomended way to authenticate in the hackathon context is to use [**Direct Login**](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login).

To get started with OBP and OAuth we recommend you use (and fork) one of our [**OAuth Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***jbfg.openbankproject.com*** !


####API documentation
* For the current **stable** API version [see 1.4.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V1.4.0). 

* For the **next stable** API version [see 2.0.0](https://jbfg-explorer.openbankproject.com/?version=2.0.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

* For the latest version **(recomended)** [see 2.1.0](https://jbfg-explorer.openbankproject.com/?version=2.1.0&list-all-banks=false&core=&psd2=&obwg=&ignoredefcat=true)

####Customer logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some example logins to test your Direct Login or OAuth flow:


     [{
        "email":"robert.rhee.kr.03@example.com",
        "password":"6e41ca",
        "user_name":"robert.rhee.kr.03@example.com"
      },{
        "email":"younghee.yoon.kr.03@example.com",
        "password":"30bf90",
        "user_name":"younghee.yoon.kr.03@example.com"
      },{
        "email":"steve.you.kr.03@example.com",
        "password":"37a964",
        "user_name":"steve.you.kr.03@example.com"
      },{
        "email":"daron.kim.kr.03@example.com",
        "password":"60ab9c",
        "user_name":"daron.kim.kr.03@example.com"
      },{
        "email":"jinho.min.kr.03@example.com",
        "password":"225274",
        "user_name":"jinho.min.kr.03@example.com"
      },{
        "email":"yongwon.choi.kr.03@example.com",
        "password":"a84a90",
        "user_name":"yongwon.choi.kr.03@example.com"
      },{
        "email":"bunjin.park.kr.03@example.com",
        "password":"7f5476",
        "user_name":"bunjin.park.kr.03@example.com"
      },{
        "email":"junhyeon.kim.kr.03@example.com",
        "password":"b5bc26",
        "user_name":"junhyeon.kim.kr.03@example.com"
      },{
        "email":"cheuk.jeon.kr.03@example.com",
        "password":"7d8289",
        "user_name":"cheuk.jeon.kr.03@example.com"
      },{
        "email":"ohjoon.song.kr.03@example.com",
        "password":"e2add3",
        "user_name":"ohjoon.song.kr.03@example.com"
      },{
        "email":"hanul.kim.kr.03@example.com",
        "password":"b7acaf",
        "user_name":"hanul.kim.kr.03@example.com"
      },{
        "email":"heyin.lee.kr.03@example.com",
        "password":"8f374a",
        "user_name":"heyin.lee.kr.03@example.com"
      },{
        "email":"martin.park.kr.03@example.com",
        "password":"58039a",
        "user_name":"martin.park.kr.03@example.com"
      },{
        "email":"jonggoo.song.kr.03@example.com",
        "password":"de5b19",
        "user_name":"jonggoo.song.kr.03@example.com"
      },{
        "email":"peter.han.kr.03@example.com",
        "password":"2015af",
        "user_name":"peter.han.kr.03@example.com"
      },{
        "email":"minji.park.kr.03@example.com",
        "password":"56ce65",
        "user_name":"minji.park.kr.03@example.com"
      },{
        "email":"sulhyun.joo.kr.03@example.com",
        "password":"381bc8",
        "user_name":"sulhyun.joo.kr.03@example.com"
      },{
        "email":"hokyu.lee.kr.03@example.com",
        "password":"db9980",
        "user_name":"hokyu.lee.kr.03@example.com"
      },{
        "email":"gilsang.park.kr.03@example.com",
        "password":"1ca739",
        "user_name":"gilsang.park.kr.03@example.com"
      },{
        "email":"soohyun.kim.kr.03@example.com",
        "password":"16dcc0",
        "user_name":"soohyun.kim.kr.03@example.com"
      }],
     

Please ask a member of the Open Bank Project team for more logins if you require. You can use this [application](https://op-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).


####FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its jbfg.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://jbfg.openbankproject.com/obp/v1.4.0
    200 OK

    https://jbfg.openbankproject.com/obp/v1.4.0/
    404 Not Found

    https://jbfg.openbankproject.com/obp/v1.4.0/banks
    200 OK

    https://jbfg.openbankproject.com/obp/v1.4.0/banks/
    200 OK {"error":"error"}

    https://jbfg.openbankproject.com/obp/v1.4.0/banks/jbfg.03.kr
    200 OK

    https://jbfg.openbankproject.com/obp/v1.4.0/banks/jbfg.03.kr/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)


####Questions / Contact?

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: [@OpenBankProject](https://twitter.com/openbankproject)

    Slack: [Open Bank Project Slack channel](https://openbankproject.slack.com) | [Get Invited](https://slack.openbankproject.com/) 

 