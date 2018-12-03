# Open Banking Project API Set-up Locally on IntelliJ                            
                                                                                 
### Get the OBP-API codebase                                                     
                                                                                 
    mkdir -p ~/obpapi-demo-install                                               
    cd obpapi-demo-install/                                                      
                                                                                 
    git clone https://github.com/OpenBankProject/OBP-API.git                     
    cd OBP-API/                                                                  
                                                                                 
    # Create detault props settings, by copying the templates                    
    cp src/main/resources/props/sample.props.template                            
src/main/resources/props/default.props                                           
                                                                                 
    cp src/main/resources/props/test.default.props.template                      
src/main/resources/props/test.default.props                                      
                                                                                 
                                                                                 
### Open IntelliJ                                                                
                                                                                 
After you've downloaded the code, you can simply open the project in IntelliJ,   
by selecting the `pom.xml` in the root directory. This contains all project      
information needed for IntelliJ to build the project.                            
![how-to-install-open-banking-api-intelliJ-step-2](/images/intelliJ/how-to-install-open-banking-api-intelliJ-step-2.png)
                                                                                 
Select the project `pom.xml`                                                     
                                                                                 
![how-to-install-open-banking-api-intelliJ-step-3](/images/intelliJ/how-to-install-open-banking-api-intelliJ-step-3.png)
Select 'open as project':                                                        
                                                                                 
![how-to-install-open-banking-api-intelliJ-step-4](/images/intelliJ/how-to-install-open-banking-api-intelliJ-step-4.png)
                                                                                 
Rebuild the project:                                                             
                                                                                 
This will take some time.                                                        
![how-to-install-open-banking-api-intelliJ-step-5](/images/intelliJ/how-to-install-open-banking-api-intelliJ-step-5.png)
                                                                                 
Wait for successful build:                                                       
                                                                                 
![how-to-install-open-banking-api-intelliJ-step-6](/images/intelliJ/how-to-install-open-banking-api-intelliJ-step-6.png)
                                                                                 
### Run Open Banking Project API (OBP-API) With IntelliJ                         
                                                                                 
Navigate to `src->test->scala`, right click and choose "Run RunWebApp":          
                                                                                 
![how-to-install-open-banking-api-intelliJ-step-7](/images/intelliJ/how-to-install-open-banking-api-intelliJ-step-7.png)
                                                                                 
This will cause the IntelliJ to build and run a test environment of OBP-API, via 
the Apache Jetty web server, listening on port `8080` by default. Visit          
`http://127.0.0.1:8080` to verify:                                               
                                                                                 
![how-to-install-open-banking-api-intelliJ-step-8](/images/intelliJ/2018/11/how-to-install-open-banking-api-intelliJ-step-8.png)

You can now play with your own OBP-API instance locally. Try creating an         
account. 