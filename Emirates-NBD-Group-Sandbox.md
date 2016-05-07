####Hello!

This is a special page for the **Emirates NBD Group** OBP API sandbox created for the [Emirates NBD Group
FinTech Challenge 2016](http://www.enbdgroupfintechchallenge.com/).

Members of the Open Bank Project team will be on site. If you have any questions, please ask us! 

TL;DR Go here: [Emirates ENBDG OBP API Sandbox](https://enbdg.openbankproject.com/) 
 
####Overview
Open Bank Project is an open source API for banks providing a common RESTful interface for developers to build customer facing applications. You can use it as a flexible toolbox of data and services to help build your ideas. For the hackathons, developers have access to *simulated* transaction data for typical customers.   

####What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM etc.. 

####What data and services can I access?
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments
* Access Customer messages
* Access data related to branches, ATMs and financial products


####API Endpoint:
[https://enbdg.openbankproject.com/obp/v2.0.0](https://enbdg.openbankproject.com/obp/v2.0.0)

####API Explorer:
Use the [OBP API Explorer](https://enbdg-apiexplorer.openbankproject.com/) to browse and test the API.



####This OBP instance contains simulated test accounts for: 

* Emirates NBD UAE
* Emirates NBD Saudi Arabia
* Emirates NBD Singapore
* Emirates NBD London
* Emirates NBD Egypt
* Emirates Islamic UAE





####Important Note to Developers:
In order to build and test your Apps, you will use two different logins:

* 1) Your developer login to get your API keys (see Application registration below)
* 2) One or more simulated customer logins to access transaction data etc. (See customer logins below)

To logout [go here] (https://enbdg.openbankproject.com)

####Application registration 
Please register your application [here](https://enbdg.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** authentication. You can also use the consumer key for "Direct Login"


####OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***enbdg.openbankproject.com*** !

####FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox...  ?

    A: No, its enbdg.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://enbdg.openbankproject.com/obp/v1.4.0
    200 OK

    https://enbdg.openbankproject.com/obp/v1.4.0/
    404 Not Found

    https://enbdg.openbankproject.com/obp/v1.4.0/banks
    200 OK

    https://enbdg.openbankproject.com/obp/v1.4.0/banks/
    200 OK {"error":"error"}

    https://enbdg.openbankproject.com/obp/v1.4.0/banks/rbs-rbs-c
    200 OK

    https://enbdg.openbankproject.com/obp/v1.4.0/banks/rbs-rbs-c/
    404 Not Found

*   Q: I'm getting 404s when POSTing

    A: Check you have the correct JSON body, headers and encoding. If in doubt, see an example [here](https://github.com/OpenBankProject/Hello-OBP-OAuth1.0a-Python/blob/master/hello_payments.py) 

*   Q: Why am I not seeing any data for the test user?

    A: Make sure you are using the correct bank_id/account_id for the user. Use the OBP API Explorer to [check](https://enbdg-apiexplorer.openbankproject.com)

*   Q: It still doesn't work. Why?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). *However* we recomend using an OAuth SDK or Direct Login [to start with] (https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS). Please ask us (see below) if you are stuck with this.


####API documentation
* For the current **stable** API version [see 1.4.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V1.4.0). 

* For the latest draft (recomended) [see 2.0.0 with the API Explorer](https://enbdg-apiexplorer.openbankproject.com/)


* Try the [OBP API Explorer](https://enbdg-apiexplorer.openbankproject.com/) to browse and test the API.


####Example Customer Logins

During the OAuth login, the user of your app will be asked for a customer username/password.

Here are some simulated customer logins to test your App / OAuth flow:

      "users":[{
        "email":"abdulrahman.unbd1.uae@example.com",
        "password":"d0b26a",
        "display_name":"Abdulrahman UNbd1 Uae"
      },{
        "email":"sultan.unbd1.uae@example.com",
        "password":"8bc616",
        "display_name":"Sultan UNbd1 Uae"
      },{
        "email":"shoaib.unbd1.uae@example.com",
        "password":"830711",
        "display_name":"Shoaib UNbd1 Uae"
      },{
        "email":"hassan.unbd1.uae@example.com",
        "password":"9df03b",
        "display_name":"Hassan UNbd1 Uae"
      },{
        "email":"aneez.unbd1.uae@example.com",
        "password":"eabdfa",
        "display_name":"Aneez UNbd1 Uae"
      },{
        "email":"siham.unbd1.uae@example.com",
        "password":"c4ae70",
        "display_name":"Siham UNbd1 Uae"
      },{
        "email":"sura.unbd1.uae@example.com",
        "password":"dff618",
        "display_name":"Sura UNbd1 Uae"
      },{
        "email":"bejoy.unbd1.uae@example.com",
        "password":"a30579",
        "display_name":"Bejoy UNbd1 Uae"
      },{
        "email":"stacy.unbd1.uae@example.com",
        "password":"fc3559",
        "display_name":"Stacy UNbd1 Uae"
      },{
        "email":"danielle.unbd1.uae@example.com",
        "password":"dd2444",
        "display_name":"Danielle UNbd1 Uae"
      },{
        "email":"abdulrahman.anbd1.ksa@example.com",
        "password":"3e3614",
        "display_name":"Abdulrahman ANbd1 Ksa"
      },{
        "email":"sultan.anbd1.ksa@example.com",
        "password":"da44f4",
        "display_name":"Sultan ANbd1 Ksa"
      },{
        "email":"shoaib.anbd1.ksa@example.com",
        "password":"b67918",
        "display_name":"Shoaib ANbd1 Ksa"
      },{
        "email":"hassan.anbd1.ksa@example.com",
        "password":"d3497e",
        "display_name":"Hassan ANbd1 Ksa"
      },{
        "email":"aneez.anbd1.ksa@example.com",
        "password":"d76e2d",
        "display_name":"Aneez ANbd1 Ksa"
      },{
        "email":"siham.anbd1.ksa@example.com",
        "password":"d8005f",
        "display_name":"Siham ANbd1 Ksa"
      },{
        "email":"sura.anbd1.ksa@example.com",
        "password":"fe9ab7",
        "display_name":"Sura ANbd1 Ksa"
      },{
        "email":"bejoy.anbd1.ksa@example.com",
        "password":"d15daf",
        "display_name":"Bejoy ANbd1 Ksa"
      },{
        "email":"stacy.anbd1.ksa@example.com",
        "password":"c88465",
        "display_name":"Stacy ANbd1 Ksa"
      },{
        "email":"danielle.anbd1.ksa@example.com",
        "password":"bf07e0",
        "display_name":"Danielle ANbd1 Ksa"
      },{
        "email":"abdulrahman.snbd1.sin@example.com",
        "password":"d4abc8",
        "display_name":"Abdulrahman SNbd1 Sin"
      },{
        "email":"sultan.snbd1.sin@example.com",
        "password":"52e204",
        "display_name":"Sultan SNbd1 Sin"
      },{
        "email":"shoaib.snbd1.sin@example.com",
        "password":"734f07",
        "display_name":"Shoaib SNbd1 Sin"
      },{
        "email":"hassan.snbd1.sin@example.com",
        "password":"300849",
        "display_name":"Hassan SNbd1 Sin"
      },{
        "email":"aneez.snbd1.sin@example.com",
        "password":"493b30",
        "display_name":"Aneez SNbd1 Sin"
      },{
        "email":"siham.snbd1.sin@example.com",
        "password":"6ac793",
        "display_name":"Siham SNbd1 Sin"
      },{
        "email":"sura.snbd1.sin@example.com",
        "password":"3e8ba7",
        "display_name":"Sura SNbd1 Sin"
      },{
        "email":"bejoy.snbd1.sin@example.com",
        "password":"2d3439",
        "display_name":"Bejoy SNbd1 Sin"
      },{
        "email":"stacy.snbd1.sin@example.com",
        "password":"be1b50",
        "display_name":"Stacy SNbd1 Sin"
      },{
        "email":"danielle.snbd1.sin@example.com",
        "password":"514865",
        "display_name":"Danielle SNbd1 Sin"
      },{
        "email":"abdulrahman.lnbd1.lon@example.com",
        "password":"b2c64b",
        "display_name":"Abdulrahman LNbd1 Lon"
      },{
        "email":"sultan.lnbd1.lon@example.com",
        "password":"d34b0b",
        "display_name":"Sultan LNbd1 Lon"
      },{
        "email":"shoaib.lnbd1.lon@example.com",
        "password":"847dde",
        "display_name":"Shoaib LNbd1 Lon"
      },{
        "email":"hassan.lnbd1.lon@example.com",
        "password":"9b6bb3",
        "display_name":"Hassan LNbd1 Lon"
      },{
        "email":"aneez.lnbd1.lon@example.com",
        "password":"0581d6",
        "display_name":"Aneez LNbd1 Lon"
      },{
        "email":"siham.lnbd1.lon@example.com",
        "password":"8c6943",
        "display_name":"Siham LNbd1 Lon"
      },{
        "email":"sura.lnbd1.lon@example.com",
        "password":"c5e5f3",
        "display_name":"Sura LNbd1 Lon"
      },{
        "email":"bejoy.lnbd1.lon@example.com",
        "password":"871c6f",
        "display_name":"Bejoy LNbd1 Lon"
      },{
        "email":"stacy.lnbd1.lon@example.com",
        "password":"8f398d",
        "display_name":"Stacy LNbd1 Lon"
      },{
        "email":"danielle.lnbd1.lon@example.com",
        "password":"d8ee91",
        "display_name":"Danielle LNbd1 Lon"
      },{
        "email":"abdulrahman.enbd1.egy@example.com",
        "password":"e6bf53",
        "display_name":"Abdulrahman ENbd1 Egy"
      },{
        "email":"sultan.enbd1.egy@example.com",
        "password":"03e8e3",
        "display_name":"Sultan ENbd1 Egy"
      },{
        "email":"shoaib.enbd1.egy@example.com",
        "password":"1bf075",
        "display_name":"Shoaib ENbd1 Egy"
      },{
        "email":"hassan.enbd1.egy@example.com",
        "password":"3a0e4e",
        "display_name":"Hassan ENbd1 Egy"
      },{
        "email":"aneez.enbd1.egy@example.com",
        "password":"706bba",
        "display_name":"Aneez ENbd1 Egy"
      },{
        "email":"siham.enbd1.egy@example.com",
        "password":"1e3ac7",
        "display_name":"Siham ENbd1 Egy"
      },{
        "email":"sura.enbd1.egy@example.com",
        "password":"b86c14",
        "display_name":"Sura ENbd1 Egy"
      },{
        "email":"bejoy.enbd1.egy@example.com",
        "password":"d92737",
        "display_name":"Bejoy ENbd1 Egy"
      },{
        "email":"stacy.enbd1.egy@example.com",
        "password":"d0251a",
        "display_name":"Stacy ENbd1 Egy"
      },{
        "email":"danielle.enbd1.egy@example.com",
        "password":"645af8",
        "display_name":"Danielle ENbd1 Egy"
      },{
        "email":"abdulrahman.inbd1.ei@example.com",
        "password":"cd02fd",
        "display_name":"Abdulrahman INbd1 Ei"
      },{
        "email":"sultan.inbd1.ei@example.com",
        "password":"424bf9",
        "display_name":"Sultan INbd1 Ei"
      },{
        "email":"shoaib.inbd1.ei@example.com",
        "password":"cf6dc1",
        "display_name":"Shoaib INbd1 Ei"
      },{
        "email":"hassan.inbd1.ei@example.com",
        "password":"15f56b",
        "display_name":"Hassan INbd1 Ei"
      },{
        "email":"aneez.inbd1.ei@example.com",
        "password":"dd2d39",
        "display_name":"Aneez INbd1 Ei"
      },{
        "email":"siham.inbd1.ei@example.com",
        "password":"bd00ea",
        "display_name":"Siham INbd1 Ei"
      },{
        "email":"sura.inbd1.ei@example.com",
        "password":"c348e1",
        "display_name":"Sura INbd1 Ei"
      },{
        "email":"bejoy.inbd1.ei@example.com",
        "password":"312014",
        "display_name":"Bejoy INbd1 Ei"
      },{
        "email":"stacy.inbd1.ei@example.com",
        "password":"39cc63",
        "display_name":"Stacy INbd1 Ei"
      },{
        "email":"danielle.inbd1.ei@example.com",
        "password":"3d2e0c",
        "display_name":"Danielle INbd1 Ei"
      }]

You can use the [Sofi application](https://enbdg-sofi.openbankproject.com) to browse your transaction data (use the above username/password).

To get different logins just for your team please ask a member of the Open Bank Project team. 

####Questions / Contact?

* To contact Open Bank Project about the use of this sandbox use:

    Email: contact@openbankproject.com (we will invite you to our Slack channel)
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**


 