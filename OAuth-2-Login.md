## Introduction
OAuth 2 is an authorization framework that enables applications to obtain limited access to user accounts on an HTTP service, in this case any OBP REST call. It works by delegating user authentication to the service that hosts the user account, and authorizing third-party applications to access the user account. OAuth 2 provides authorization flows for web and desktop applications, and mobile devices.

## OAuth2 Roles
* Resource Owner
* Client
* Resource Server
* Authorization Server

## Resource Owner: User
The resource owner is the user who authorizes an application to access their account. The application's access to the user's account is limited to the "scope" of the authorization granted (e.g. openid).

## Authorization Server: API
The authorization server verifies the identity of the user then issues access tokens to the application.
E.g. [MITREid Connect](https://github.com/mitreid-connect/OpenID-Connect-Java-Spring-Server)

## Resource Server: API
The resource server hosts the protected user resources.
E.g. [OP-API](https://github.com/OpenBankProject/OBP-API)

## Client: Application
The client is the application that wants to access the user's resource. In order to do that, it must be authorized by the user, and the authorization must be validated by the Authorization Server: API.

## Authorization Grant
OAuth 2 defines four grant types, each of which is useful in different cases:
* **Authorization Code:** used with server-side Applications
* **Implicit:** used with Mobile Apps or Web Applications (applications that run on the user's device)
* **Resource Owner Password Credentials:** used with trusted Applications, such as those owned by the service itself
* **Client Credentials:** used with Applications API access

**OBP-API** supports at the moment only **Authorization Code**