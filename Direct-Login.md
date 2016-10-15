## TL;DR


###1) Get your App key

On the OBP API portal click the **Get App Key** button. You may need to register/login first.
Copy and paste the conumser key for step two below. 

###2) Authenticate


Using your favorite http client:

	POST /my/logins/direct

Body

	Leave Empty!


Headers:

	Content-Type:  application/json  


    Authorization: DirectLogin username="jane@example.com",
                    password="the-password-of-jane",
                    consumer_key="your-consumer-key-from-step-one"

Here is it all together:

	POST /my/logins/direct HTTP/1.1
	Authorization: DirectLogin username="abdul@example.com",   password="686876",  consumer_key="GET-YOUR-OWN-API-KEY-FROM-THE-OBP"
	Content-Type: application/json
	Cookie: JSESSIONID=7h1ssu6d7j151u08p37a6tsx1
	Host: 127.0.0.1:8080
	Connection: close
	User-Agent: Paw/2.3.3 (Macintosh; OS X/10.11.3) GCDHTTPRequest
	Content-Length: 0




You should recieve a token:

	{"token":"a-long-token-string"}

###3) Make authenticated API calls

In subsequent calls you can use the token received in step 2 

e.g.


Action:

	PUT /obp/v2.1.0/banks/{obp-bank-x-gh}/accounts/{my-new-account_id}

Body:
	
{  "user_id":"",  "label":"CURRENT",  "type":"Label",  "balance":{    "currency":"EUR",    "amount":"0"  }}
Headers:

	Content-Type:  application/json
	
	Authorization: DirectLogin token="your-token-from-step-2"

Here is another example:
	
	PUT /obp/v2.0.0/banks/enbd-egy--p3/accounts/newaccount1 HTTP/1.1
	Authorization: DirectLogin token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyIiOiIifQ.C8hJZNPDI59OOu78pYs4BWp0YY_21C6r4A9VbgfZLMA"
	Content-Type: application/json
	Cookie: JSESSIONID=7h1ssu6d7j151u08p37a6tsx1
	Host: 127.0.0.1:8080
	Connection: close
	User-Agent: Paw/2.3.3 (Macintosh; OS X/10.11.3) GCDHTTPRequest
	Content-Length: 60

	{"type":"CURRENT","balance":{"currency":"USD","amount":"0"}}	


###More information

   Parameter names and values are case sensitive.  
   The following parameters must be sent by the client to the server:

       username
         The name of the user to authenticate.

       password
         The password used to authenticate user. Alphanumeric string.

       consumer_key
         The application identifier. Generated on OBP side via
         /consumer-registration endpoint.


  Each parameter MUST NOT appear more than once per request.
