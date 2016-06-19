####Hello!

This is a special page for the **BNP Paribas** OBP API sandbox created for the [BNP Paribas International Hackathon](https://international-hackathon.bnpparibas/) on June 17-19 2016 in Brussels, Istanbul, Paris, Rome, Berlin, London and San Fransisco.  


####Status
This document may be updated. 

####Overview
Open Bank Project is an open source API for banks that provides a RESTful interface for developers to build customer facing applications without needing to code for each bank and/or account type differently. You can use it as a flexible toolbox of data and services to help realise (a.k.a. hack!) your ideas together. For these hackathons, developers have access to *simulated* transaction data for imaginary customers and anonymised data which requires explicit permision to access (see below).   

####What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM, Data Analytics etc.. 

####What data and services can I access?

This OBP instance contains a mixture of dummy customer related data (see the list below) and anonymised BNP Paribas warehouse data. 

####Dummy Customer related data / services include:
 
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments (Transaction Requests)
* Onboard Customers (KYC etc.)


####Anonymised Data Warehouse data:

To get access to the Anonymised Data Warehouse data please

1) **Logout** here https://bnpparibas-api.openbankproject.com/

2) **Register** a username / password that will be used in your App to get access to the anonymised datawarehouse data. 

3) **Login** here as that user https://bnpparibas-apiexplorer.openbankproject.com/

4) **Get the user_id of this user** using the API / API Explorer https://bnpparibas-apiexplorer.openbankproject.com/?version=2.0.0&ignoredefcat=true#2_0_0-getCurrentUser

5) **Send us your Full Name, Project Name, email and the user_id(s) that should access this data** to contact@tesobe.com or via Slack.

6) **Once we have granted you access we will notifiy you on Slack** 

7) **Now you can use the end point documented at [https://bnpparibas-apiexplorer.openbankproject.com/#2_0_0-elasticSearchWarehouse](Search Warehouse) 


####Available types in the warehouse:

* Types at index production001:
CUSTOMER, TRANSACTION, YEARLY_CUSTOMER_CHARGE, CONTRACT, CUSTOMER_DECLARED_PRODUCT, CUSTOMER_TAX, ASSET, INCOME, SME, MARKET

####Search Warehouse examples:


    To get all TRANSACTIONs:

     /search/warehouse/df=_type&q=TRANSACTION

    To get all ASSET records for specified customer: 

     /search/warehouse/esType=ASSET&df=customer_id&q=000000000000262237

    To get CUSTOMERs from the production002 use:

     /search/warehouse/esType=CUSTOMER&q=_index:production002

    If you want to "page" through many records, change the "from": 


	{
	    "from" : 0, "size" : 2,
	    "query" : {
	        "term" : { "customer_id" : "000000000000262237" }
	    }
	}

        Which must be urlencoded:

	/search/warehouse/source=%7B%0D%0A++++%22from%22+%3A+0%2C+%22size%22+%3A+2%2C%0D%0A++++%22query%22+%3A+%7B%0D%0A++++++++%22term%22+%3A+%7B+%22customer_id%22+%3A+%22000000000000262237%22+%7D%0D%0A++++%7D%0D%0A%7D

	{
	    "from" : 2, "size" : 2,
	    "query" : {
	        "term" : { "customer_id" : "000000000000262237" }
	    }
	}

	/search/warehouse/source=%7B%0D%0A++++%22from%22+%3A+2%2C+%22size%22+%3A+2%2C%0D%0A++++%22query%22+%3A+%7B%0D%0A++++++++%22term%22+%3A+%7B+%22customer_id%22+%3A+%22000000000000262237%22+%7D%0D%0A++++%7D%0D%0A%7D


For more information about Elastic Search query syntax see [https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax](here)


8) **If you have questions** please post to the BNPP-ih-2016 channel on Slack.

For a list of fieldnames available to search [please use the private slack channel here](https://openbankproject.slack.com/messages/bnpp-ih-2016/)

####Application registration 
You will need to register your application [here](https://bnpparibas-api.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** or **Direct Login** authentication.


####Direct Login
For hackathon situations, unless you are already familiar / connected to our OAuth server, we recommend Direct Login.
See the [Direct Login instructions here](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login)


####OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***bnpparibas-api.openbankproject.com*** !

####FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its bnpparibas-api.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://bnpparibas-api.openbankproject.com/obp/v1.4.0
    200 OK

    https://bnpparibas-api.openbankproject.com/obp/v1.4.0/
    404 Not Found

    https://bnpparibas-api.openbankproject.com/obp/v1.4.0/banks
    200 OK

    https://bnpparibas-api.openbankproject.com/obp/v1.4.0/banks/
    200 OK {"error":"error"}

    https://bnpparibas-api.openbankproject.com/obp/v1.4.0/banks/bnpparibas-xx-a1
    200 OK

    https://bnpparibas-api.openbankproject.com/obp/v1.4.0/banks/bnpparibas-xx-a1/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this.


####API documentation
* For the current **stable** API version [see 1.3.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V1.3.0). 

* For the latest version (recomended) [see 2.0.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V2.0.0)

####Customer logins

During the OAuth login or Direct Login, the user of your app will be asked for a customer username/password.

Here are some example logins (email / password) to test your Direct Login or OAuth flow:


    "email":"robin.fr.04@example.com",
    "password":"ed8992",
    "display_name":"Robin Fr.04"

    "email":"suzanne.fr.04@example.com",
    "password":"29200a",
    "display_name":"Suzanne Fr.04"

    "email":"nathan.fr.04@example.com",
    "password":"ca577d",
    "display_name":"Nathan Fr.04"

    "email":"ellie.fr.04@example.com",
    "password":"3a02dd",
    "display_name":"Ellie Fr.04"



Note: In order to access the proper simulated accounts, please ask a member of the Open Bank Project team for a login. You can use this [application](https://bnpparibas-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

####Questions / Contact?
* For questions about the hackathon events please see:
 
 		http://www.international-hackathon.bnpparibas

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**

    Slack: https://openbankproject.slack.com 

 