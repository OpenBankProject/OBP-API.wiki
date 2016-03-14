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


You should recieve a token:

	{"token":"a-long-token-string"}

###3) Make authenticated API calls

In subsequent calls you can use the token received in step 2 

e.g.


Action:

	POST /obp/v2.0.0/banks/obp-bankx-n/accounts/my-new-account-id

Body:
	
	{  "type":"CURRENT",  "balance":{    "currency":"USD",    "amount":"0"  }}

Headers:

	Content-Type:  application/json
	
	Authorization: DirectLogin token="your-token-from-step-2"
	
	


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
