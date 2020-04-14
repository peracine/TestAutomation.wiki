>System testing focuses on the behavior and capabilities of a whole system or product, often considering the end-to-end tasks the system can perform and the non-functional behaviors it exhibits while performing those tasks.  
>ISTQB  

## Presentation
System testing belong to 'white box' testing and does not require any programming knowledge, but automation requires programming/scripting skills. The system to test can have a UI (web/desktop application) or not (API). The API has already been tested during the integration test.  
A WebDriver (Selenium) will be used to test the UI. It can be utilised in combination with a unit test framework (xUnit) or a BDD/ATDD framework (MSpec).

## Installation
```ps
PM> Install-Package Selenium.WebDriver
PM> Install-Package Selenium.Support
PM> Install-Package Selenium.WebDriver.ChromeDriver

PM> Install-Package Machine.Specifications
PM> Install-Package Machine.Specifications.Runner.VisualStudio
PM> Install-Package Machine.Specifications.Should
```

