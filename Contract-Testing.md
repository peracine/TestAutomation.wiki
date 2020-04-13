**Contract testing** is a technique for testing an integration point by checking each application in isolation to ensure the messages it sends or receives conform to a shared understanding that is documented in a "contract".  
https://docs.pact.io/#what-is-contract-testing

## Terminology
**Consumer**: An application that makes use of the functionality or data from another application to do its job.  
**Provider**: An application (often called a service) that provides functionality or data for other applications to use, often via an API.  
**Contract**: Agreement between provider and consumer.

## Using Pact.Net
### Installation
```ps
PM> Install-Package PactNet.Windows
```
### Workflow
[[images/ContractTests_PactNet.png]]

**Service Consumer**  
1) Build your client (http client).  
2) Describe and configure the pact as a service consumer with a mock service.  
3) Write the test method (GWT pattern).  
4) Generate the Pact file (json) by running the test method.

**Service Provider**  
1) Create the API. 
2) Write the test method. Tell the provider it needs to honour the Pact file by calling the 'Verify' method.  
3) Run the test method.

### Limitation
Concurrency problems may occur when running all tests simultaneously against the Mock Provider Service. Running synchronously 'Consumer' test methods avoid troubles.  xUnit allows this by grouping test classes in the same ```Collection``` or by configuring ```maxthreads``` in xunit.runner.json.



https://medium.com/better-practices/consumer-driven-contract-testing-using-postman-f3580dba5370
https://martinfowler.com/articles/consumerDrivenContracts.html