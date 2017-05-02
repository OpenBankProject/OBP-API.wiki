#### Hello!

This is a special page for the **BNP Paribas** OBP API sandbox created for the [BNP Paribas International Hackathon](https://international-hackathon.bnpparibas/) on June 09-11 2017 in Berlin, Brussels, Istanbul, Luxemburg, Nanjing, Paris, Rome, San Francisco, Singapore and Warsaw.  


#### Status
This document may be updated. 

#### Overview
Open Bank Project is an open source API for banks that provides a RESTful interface for developers to build customer facing applications without needing to code for each bank and/or account type differently. You can use it as a flexible toolbox of data and services to help realise (a.k.a. hack!) your ideas together. For these hackathons, developers have access to *simulated* transaction data for imaginary customers and anonymised data which requires explicit permision to access (see below).   

#### What sort of applications can I build with the OBP API?
Customer facing retail banking and fintech applications for consumers, SMEs, associations, charities, governments and NGOs; including (but not limited to!) Personal Finance Management (PFM) Solutions, online accounting integration, financial widgets, Savings Apps, Education Apps, Gamification, Peace of Mind Apps, Transparency Apps, Crowd funding, on boarding, CRM, Data Analytics etc.. 

#### What data and services can I access?

This OBP instance contains a mixture of dummy customer related data (see the list below) and anonymised BNP Paribas warehouse data. 

#### Dummy Customer related data / services include:
 
* Account information, balance and transaction history of multiple bank accounts
* Enrich bank transactions with metadata (tags, comments, urls and geolocation) for example to link a receipt or video to a transaction
* Create/Access different views on accounts. Each view grants a subset of the data to a restricted group of users. For example, a customer could offer special views on his account to his accountants, auditors or regulators. A charity might open their accounts to the public
* Initiate payments (Transaction Requests)
* Onboard Customers (KYC etc.)


#### Anonymised Data Warehouse data:

**Please note: Access to the Anonymised Data Warehouse is restricted to the participants of the Internatational Hackathon**

1) **Logout** here https://bnpparibas-api.openbankproject.com/

2) **Register** a username / password that will be used in your App to get access to the anonymised datawarehouse data. 

3) **Login** here as that user https://bnpparibas-apiexplorer.openbankproject.com/

4) **Get the user_id of this user** using the API / API Explorer https://bnpparibas-apiexplorer.openbankproject.com/?version=2.0.0&ignoredefcat=true#2_0_0-getCurrentUser

5) **Send us your Full Name, Project Name, email and the user_id(s) that should access this data** to contact@tesobe.com or via Slack.

6) **Once we have granted you access we will notifiy you on Slack** 

7) **Now you can use the end point** documented at [Search Warehouse](https://bnpparibas-apiexplorer.openbankproject.com/#2_0_0-elasticSearchWarehouse) 


#### Available indices in the warehouse:

* 20170421-declared-products, 20170421-sme-transactions, 20170421-transactions, 20170421-contracts, 20170421-taxes, 20170421-charges, 20170421-revenues, 20170421-individual-clients, 20170421-markets, 20170421-sme-client, 20170421-assets, 20170421-sme-contracts

#### Search Warehouse examples

* To get all clients' transactions: `https://bnpparibas-api.openbankproject.com/obp/v2.0.0/search/warehouse/df=_index&q=20170421-transactions`

* To page through all transactions (use size=1 and from=n). Note: q is required. The default field (`df`) is set to `_index`. Thus we search for records in index `20170421-transactions`: `https://bnpparibas-api.openbankproject.com/obp/v2.0.0/search/warehouse/df=_index&q=20170421-transactions&size=1&from=34`

* To page through transactions of one particular customer: `https://bnpparibas-api.openbankproject.com/obp/v2.0.0/search/warehouse/q=_index:20170421-transactions%20AND%20customer_id:469345&size=10&from=0`

* To get all asset records for a specified customer: `https://bnpparibas-api.openbankproject.com/obp/v2.0.0/search/warehouse/q=_index:20170421-assets%20AND%20customer_id:449188`

* To get individual clients use: `https://bnpparibas-api.openbankproject.com/obp/v2.0.0/search/warehouse/q=_index:20170421-individual-clients`


For more information about Elastic Search query syntax see [https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax](here)


8) **If you have questions** please post to the `api_sandbox_support` channel on `bnpp-intnl-hacktn2017`'s Slack.

For a list of field names available to search [please use the private slack channel here](https://bnpp-intnl-hacktn2017.slack.com/messages/C520B9LNP/details)

#### Application registration 
You will need to register your application [here](https://bnpparibas-api.openbankproject.com/consumer-registration). You will get a consumer key and consumer secret for the calls requiring **OAuth** or **Direct Login** authentication.


#### Direct Login
For hackathon situations, unless you are already familiar / connected to our OAuth server, we recommend Direct Login.
See the [Direct Login instructions here](https://github.com/OpenBankProject/OBP-API/wiki/Direct-Login)


#### OAuth
To get started with OBP and OAuth we recommend you use (and fork) one of our [**Starter SDKs**](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-Client-SDKS)
 
**Note**: Many examples in the docs / SDKs use the general OBP sandbox domain. Make sure you use the correct domain in all calls i.e. ***bnpparibas-api.openbankproject.com*** !

#### FAQ:

*   Q: I'm getting a 401 even if I enter the right consumer key and secret. Is the endpoint: apisandbox... correct ?

    A: No, its bnpparibas-api.openbankproject.com

*   Q: I'm getting 404's / errors

    A: Avoid trailing slashes:

    https://bnpparibas-api.openbankproject.com/obp/v2.2.0
    200 OK

    https://bnpparibas-api.openbankproject.com/obp/v2.2.0/
    404 Not Found

    https://bnpparibas-api.openbankproject.com/obp/v2.2.0/banks
    200 OK

    https://bnpparibas-api.openbankproject.com/obp/v2.2.0/banks/
    200 OK {"error":"error"}

    https://bnpparibas-api.openbankproject.com/obp/v2.2.0/banks/bnpparibas.07.fr
    200 OK

    https://bnpparibas-api.openbankproject.com/obp/v2.2.0/banks/bnpparibas.07.fr/
    404 Not Found


*   Q: Why doesn't it work?

    A: Double check parameters are spelt correctly (including http vs https etc.)

    A: Check your encoding (use UTF8)

 

Technical details about the OAuth flow including getting a request token, redirecting the user, getting an access token and accessing protected resources are available [here](https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server). Please ask us (see below) if you are stuck with this.


#### API documentation
* For the current **stable** API version [see 1.4.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V1.4.0). 

* For the latest version (recomended) [see 2.2.0](https://github.com/OpenBankProject/OBP-API/wiki/REST-API-V2.2.0)

#### Customer logins

During the OAuth login or Direct Login, the user of your app will be asked for a customer username/password.

Here are some example logins (user_name / password) to test your Direct Login or OAuth flow:


    "user_name":"robin.fr.07@example.com",
    "password":"5784df",
    "display_name":"Robin Fr.07"

    "user_name":"suzanne.fr.07@example.com",
    "password":"b62128",
    "display_name":"Suzanne Fr.07"

    "user_name":"nathan.fr.07@example.com",
    "password":"1d77d6",
    "display_name":"Nathan Fr.07"

    "user_name":"ellie.fr.07@example.com",
    "password":"a3408b",
    "display_name":"Ellie Fr.07"



Note: In order to access the proper simulated accounts, please ask a member of the Open Bank Project team for a login. You can use this [application](https://bnpparibas-sofi.openbankproject.com) which also uses OAuth to browse your transaction data (use the above username/password).

#### Questions / Contact?
* For questions about the hackathon events please see:
 
 		http://www.international-hackathon.bnpparibas

* To contact Open Bank Project use:

    Email: contact@openbankproject.com 
 		
    Twitter: **[@OpenBankProject](https://twitter.com/openbankproject)**

    Slack: https://openbankproject.slack.com 

 