Open Banking Project (OBP) is made up of several tools

- API Explorer ([demo](https://apiexplorersandbox.openbankproject.com/), [code](https://github.com/OpenBankProject/API-Explorer))
    - The complete OBP API reference 
- OBP API ([demo](https://apisandbox.openbankproject.com/), [code](https://github.com/OpenBankProject/OBP-API))
    - The core product, provides a RESTFUL Open Banking implementation  

- OBP API-Manager ([demo](https://apimanagersandbox.openbankproject.com/), [code](https://github.com/OpenBankProject/API-Manager))
    - Use case: For banks to manage access to their OBP API instance e.g. permissions, access. It sends authenticated ajax requests to OBP API instances to change permissions etc

- OBP Tester ([demo](https://apitestersandbox.openbankproject.com/), [code](https://github.com/OpenBankProject/API-Tester))
    - Not to be confused with *code testing* the API Tester is a tool to help Banks with their integration. A visual tool to send and see message flows/responses. End to end testing includes the connector / kafka. It sends its requests to an OBP API instance. 