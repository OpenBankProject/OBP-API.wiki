1. DirectLogin

1.1.  Authentication

   An authentication request includes several parameters.  Parameter
   names and values are case sensitive.  Clients make authentication
   requests by adding them to the HTTP request header as follows:

   1.  The client assigns value to each of these REQUIRED (unless
       specified otherwise) protocol parameters:

       username
         The name of the user to authenticate.

       password
         The secret key used to authenticate user. Alphanumeric string.

       consumer_key
         The application identifier. Generated on OBP side via
         /consumer-registration endpoint.


   2.  The protocol parameters are added to the request header as
       described below. Each parameter MUST NOT appear more than
       once per request.

   3.  The client sends the authentication HTTP request to the server.

   For example, to make the HTTP authentication request, the client
   adds the parameters to the request using the HTTP "Authorization"
   header field:

     Authorization: DirectLogin username="test@actual.email.adr",
                    password="justasecret",
                    consumer_key="2rcrc3dkgahexv2xctrthkzqaqjxkdxxkq"

   The server authenticates the user and returns back the token string,
   which is then used in subsequent requests.


1.2.  Authenticated requests

   An authenticated request includes single parameter in HTTP request
   header:

       token
         The token value used to associate the request with the
         resource owner.

   For example, to make the HTTP authenticted request, the client
   adds the parameter to the request using the HTTP "Authorization"
   header field:

     Authorization: DirectLogin token="tokenstringgoeshere"
