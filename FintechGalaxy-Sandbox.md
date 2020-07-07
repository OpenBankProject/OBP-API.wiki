#### Hello!

Welcome! This page is about the **Fintech Galaxy** OBP API sandbox.

#### TL;DR

Useful links and minimal instructions:

1) The OBP API:

https://finx22openplatform.fintech-galaxy.com/

2) The API Explorer:

https://finx22openplatform-explorer.fintech-galaxy.com

3) Example data on Social Finance (An App to browse the transactions, edit counterparties etc.):

https://finx22openplatform-sofit.fintech-galaxy.com/

Login with the credentials below or more examples below
 
        username / password : Robert.Uk.01 / X!4835cca5





4) The latest STABLE and DRAFT APIs endpoints are:

https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0

https://finx22openplatform.fintech-galaxy.com/obp/v3.1.0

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
* Enrich bank transactions with metadata (tags, comments, URLs and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Access Customer messages
* Access data related to branches, ATMs and financial products


#### API Endpoint:
[https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0](https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0)

#### API Explorer:
Use the [OBP API Explorer](https://finx22openplatform-explorer.fintech-galaxy.com) to browse and test the API.



#### This OBP instance contains simulated test accounts for test banks: 
* [Bank X](https://finx22openplatform-explorer.fintech-galaxy.com/?bank_id=obp-bankx-n)
* [Bank Y](https://finx22openplatform-explorer.fintech-galaxy.com/?bank_id=obp-banky-n) 




#### Important Note to Developers:
In order to build and test your Apps, you will use **two** different logins:

* 1) Your developer login to get your API keys (see Application registration below)
* 2) One or more simulated customer logins to access transaction data etc. (See customer logins below)


#### Application registration 
Please register your application [here](https://finx22openplatform.fintech-galaxy.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** authentication.


#### OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Make sure you use the correct domain in all calls i.e. for this sandbox use: **finx22openplatform.fintech-galaxy.com** !

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: rbs...  ?

    A: No, its finx22openplatform.fintech-galaxy.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0
    200 OK

    https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0/
    404 Not Found

    https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0/banks
    200 OK

    https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0/banks/
    200 OK {"error":"error"}

    https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0/banks/ftg.01.aedu.aedu
    200 OK

    https://finx22openplatform.fintech-galaxy.com/obp/v4.0.0/banks/ftg.01.aedu.aedu/
    404 Not Found

*   Q: I'm getting 404s when POSTing

    A: Check you have the correct JSON body, headers and encoding. If in doubt, see an example [here](https://github.com/OpenBankProject/Hello-OBP-OAuth1.0a-Python/blob/master/hello_payments.py) 

*   Q: Why am I not seeing any data for the test user?

    A: Make sure you are using the correct bank_id/account_id for the user. Use the OBP API Explorer to [check](https://finx22openplatform-explorer.fintech-galaxy.com)

*   Q: It still doesn't work. Why?

    A: Double-check parameters are spelled correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this. Also you may like to [use this tutorial on OAuth](http://obp.sckhoo.com/)


#### API documentation

* See the [OBP API Explorer](https://finx22openplatform-explorer.fintech-galaxy.com) to browse and test the API.


#### Customer logins

Here are some simulated customer logins to test your App / Authentication flow 

(use [API Explorer](https://finx22openplatform-explorer.fintech-galaxy.com) to see which banks each user has accounts at): 

{"user_name":"Robert.Uk.01","password":"X!4835cca5","email":"robert.uk.01@x.y"},
{"user_name":"Susan.Uk.01","password":"X!8ebb9ed1","email":"susan.uk.01@x.y"},
{"user_name":"Anil.Uk.01","password":"X!e5a4b90d","email":"anil.uk.01@x.y"},
{"user_name":"Ellie.Uk.01","password":"X!c625005a","email":"ellie.uk.01@x.y"},
{"user_name":"Rosalie.Uk.01","password":"X!be2cabb8","email":"rosalie.uk.01@x.y"},
{"user_name":"Chris.Uk.01","password":"X!50c8e9c0","email":"chris.uk.01@x.y"},
{"user_name":"Dennis.Uk.01","password":"X!37ed5114","email":"dennis.uk.01@x.y"},
{"user_name":"Jane.Uk.01","password":"X!5510bdf0","email":"jane.uk.01@x.y"},
{"user_name":"Emma.Uk.01","password":"X!5a4dee19","email":"emma.uk.01@x.y"},
{"user_name":"Sebastien.Uk.01","password":"X!7b44c7c2","email":"sebastien.uk.01@x.y"},
{"user_name":"Wim.Uk.01","password":"X!7865dd03","email":"wim.uk.01@x.y"},
{"user_name":"Simon.Uk.01","password":"X!567d2572","email":"simon.uk.01@x.y"},
{"user_name":"Jean-paul.Uk.01","password":"X!a73689d0","email":"jean-paul.uk.01@x.y"},
{"user_name":"Elise.Uk.01","password":"X!e62455db","email":"elise.uk.01@x.y"},
{"user_name":"Eleanor.Uk.01","password":"X!6dc432e5","email":"eleanor.uk.01@x.y"},
{"user_name":"Rami.Aedu.01","password":"X!58147ee5","email":"rami.aedu.01@x.y"},
{"user_name":"Zahra.Aedu.01","password":"X!14ccb117","email":"zahra.aedu.01@x.y"},
{"user_name":"Asil.Aedu.01","password":"X!08127d22","email":"asil.aedu.01@x.y"},
{"user_name":"Alia.Aedu.01","password":"X!a3b5ce11","email":"alia.aedu.01@x.y"},
{"user_name":"Meriem.Aedu.01","password":"X!48d202a1","email":"meriem.aedu.01@x.y"},
{"user_name":"Yusuf.Aedu.01","password":"X!705905cd","email":"yusuf.aedu.01@x.y"},
{"user_name":"Walid.Aedu.01","password":"X!23e4ad14","email":"walid.aedu.01@x.y"},
{"user_name":"Yasmine.Aedu.01","password":"X!de8b5a53","email":"yasmine.aedu.01@x.y"},
{"user_name":"Amina.Aedu.01","password":"X!4a9f18e8","email":"amina.aedu.01@x.y"},
{"user_name":"Samir.Aedu.01","password":"X!698dc37c","email":"samir.aedu.01@x.y"},
{"user_name":"Othman.Aedu.01","password":"X!ead53209","email":"othman.aedu.01@x.y"},
{"user_name":"Khalil.Aedu.01","password":"X!0136038d","email":"khalil.aedu.01@x.y"},
{"user_name":"Amir.Aedu.01","password":"X!f0689e04","email":"amir.aedu.01@x.y"},
{"user_name":"Elissa.Aedu.01","password":"X!857a8a3b","email":"elissa.aedu.01@x.y"},
{"user_name":"Eleanor.Aedu.01","password":"X!8d9ac023","email":"eleanor.aedu.01@x.y"},
{"user_name":"Rami.Eg.01","password":"X!21fa55bf","email":"rami.eg.01@x.y"},
{"user_name":"Zahra.Eg.01","password":"X!92b05754","email":"zahra.eg.01@x.y"},
{"user_name":"Asil.Eg.01","password":"X!b979e5fa","email":"asil.eg.01@x.y"},
{"user_name":"Alia.Eg.01","password":"X!ce990dea","email":"alia.eg.01@x.y"},
{"user_name":"Meriem.Eg.01","password":"X!9ae71b73","email":"meriem.eg.01@x.y"},
{"user_name":"Yusuf.Eg.01","password":"X!d0a8b8b8","email":"yusuf.eg.01@x.y"},
{"user_name":"Walid.Eg.01","password":"X!4c222b24","email":"walid.eg.01@x.y"},
{"user_name":"Yasmine.Eg.01","password":"X!6e33a5c9","email":"yasmine.eg.01@x.y"},
{"user_name":"Amina.Eg.01","password":"X!133210e1","email":"amina.eg.01@x.y"},
{"user_name":"Samir.Eg.01","password":"X!c03796af","email":"samir.eg.01@x.y"},
{"user_name":"Othman.Eg.01","password":"X!92ad0df6","email":"othman.eg.01@x.y"},
{"user_name":"Khalil.Eg.01","password":"X!a81a0adb","email":"khalil.eg.01@x.y"},
{"user_name":"Amir.Eg.01","password":"X!6b5af8aa","email":"amir.eg.01@x.y"},
{"user_name":"Elissa.Eg.01","password":"X!e770918b","email":"elissa.eg.01@x.y"},
{"user_name":"Eleanor.Eg.01","password":"X!92710083","email":"eleanor.eg.01@x.y"},
{"user_name":"Rami.Sar.01","password":"X!4e2f76dd","email":"rami.sar.01@x.y"},
{"user_name":"Zahra.Sar.01","password":"X!120b29ec","email":"zahra.sar.01@x.y"},
{"user_name":"Asil.Sar.01","password":"X!5c76adf8","email":"asil.sar.01@x.y"},
{"user_name":"Alia.Sar.01","password":"X!d2ebca69","email":"alia.sar.01@x.y"},
{"user_name":"Meriem.Sar.01","password":"X!71c5aab8","email":"meriem.sar.01@x.y"},
{"user_name":"Yusuf.Sar.01","password":"X!7530bf46","email":"yusuf.sar.01@x.y"},
{"user_name":"Walid.Sar.01","password":"X!0dd69aeb","email":"walid.sar.01@x.y"},
{"user_name":"Yasmine.Sar.01","password":"X!523ca0bc","email":"yasmine.sar.01@x.y"},
{"user_name":"Amina.Sar.01","password":"X!b0fe44b3","email":"amina.sar.01@x.y"},
{"user_name":"Samir.Sar.01","password":"X!864f6380","email":"samir.sar.01@x.y"},
{"user_name":"Othman.Sar.01","password":"X!c39db147","email":"othman.sar.01@x.y"},
{"user_name":"Khalil.Sar.01","password":"X!7f6acc9d","email":"khalil.sar.01@x.y"},
{"user_name":"Amir.Sar.01","password":"X!cf3dac1d","email":"amir.sar.01@x.y"},
{"user_name":"Elissa.Sar.01","password":"X!e509fd5a","email":"elissa.sar.01@x.y"},
{"user_name":"Eleanor.Sar.01","password":"X!c27ffc34","email":"eleanor.sar.01@x.y"},
{"user_name":"Rami.Jo.01","password":"X!e5250f8e","email":"rami.jo.01@x.y"},
{"user_name":"Zahra.Jo.01","password":"X!b42f834a","email":"zahra.jo.01@x.y"},
{"user_name":"Asil.Jo.01","password":"X!009eb9fb","email":"asil.jo.01@x.y"},
{"user_name":"Alia.Jo.01","password":"X!033d0e80","email":"alia.jo.01@x.y"},
{"user_name":"Meriem.Jo.01","password":"X!3a5321cd","email":"meriem.jo.01@x.y"},
{"user_name":"Yusuf.Jo.01","password":"X!abed11f7","email":"yusuf.jo.01@x.y"},
{"user_name":"Walid.Jo.01","password":"X!87b5e432","email":"walid.jo.01@x.y"},
{"user_name":"Yasmine.Jo.01","password":"X!2e728b51","email":"yasmine.jo.01@x.y"},
{"user_name":"Amina.Jo.01","password":"X!dbfd5898","email":"amina.jo.01@x.y"},
{"user_name":"Samir.Jo.01","password":"X!e1bb3791","email":"samir.jo.01@x.y"},
{"user_name":"Othman.Jo.01","password":"X!d656d311","email":"othman.jo.01@x.y"},
{"user_name":"Khalil.Jo.01","password":"X!ed568c7f","email":"khalil.jo.01@x.y"},
{"user_name":"Amir.Jo.01","password":"X!0d77a340","email":"amir.jo.01@x.y"},
{"user_name":"Elissa.Jo.01","password":"X!2a78b9fd","email":"elissa.jo.01@x.y"},
{"user_name":"Eleanor.Jo.01","password":"X!d3f2f0ca","email":"eleanor.jo.01@x.y"},
{"user_name":"Rami.Bh.01","password":"X!6232d0e4","email":"rami.bh.01@x.y"},
{"user_name":"Zahra.Bh.01","password":"X!61c688ce","email":"zahra.bh.01@x.y"},
{"user_name":"Asil.Bh.01","password":"X!8d5f6a8d","email":"asil.bh.01@x.y"},
{"user_name":"Alia.Bh.01","password":"X!7a4dc70d","email":"alia.bh.01@x.y"},
{"user_name":"Meriem.Bh.01","password":"X!df8d7676","email":"meriem.bh.01@x.y"},
{"user_name":"Yusuf.Bh.01","password":"X!8077d61a","email":"yusuf.bh.01@x.y"},
{"user_name":"Walid.Bh.01","password":"X!c70da050","email":"walid.bh.01@x.y"},
{"user_name":"Yasmine.Bh.01","password":"X!35d6fdab","email":"yasmine.bh.01@x.y"},
{"user_name":"Amina.Bh.01","password":"X!c12567d9","email":"amina.bh.01@x.y"},
{"user_name":"Samir.Bh.01","password":"X!0e991d54","email":"samir.bh.01@x.y"},
{"user_name":"Othman.Bh.01","password":"X!4027001c","email":"othman.bh.01@x.y"},
{"user_name":"Khalil.Bh.01","password":"X!41092198","email":"khalil.bh.01@x.y"},
{"user_name":"Amir.Bh.01","password":"X!412ebcb1","email":"amir.bh.01@x.y"},
{"user_name":"Elissa.Bh.01","password":"X!d399ba23","email":"elissa.bh.01@x.y"},
{"user_name":"Eleanor.Bh.01","password":"X!f83276c6","email":"eleanor.bh.01@x.y"}
---
To get different logins just for you / your team, please ask a member of the Open Bank Project team. 

You can use this [application](https://finx22openplatform-sofit.fintech-galaxy.com) which also uses OAuth to browse your transaction data (use the above username/passwords).

#### Questions / Contact?

* To contact Fintech Galaxy, use:

    Email: OpenAPI@fintech-galaxy.com
 		
    Twitter: **[@FintechGalaxy](https://twitter.com/FintechGalaxy)**

    Slack: [openbankproject.slack.com/](https://openbankproject.slack.com/) Please email or tweet us for access

* To contact Open Bank Project, use:

    Email: contact@openbankproject.com 
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**

    Slack: [openbankproject.slack.com/](https://openbankproject.slack.com/) Please email or tweet us for access
