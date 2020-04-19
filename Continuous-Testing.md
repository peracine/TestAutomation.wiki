## Unit/integration tests  
Many CI applications can recognised and run test assemblies with very few lines of code.  

[[images/ContinuousTesting.png]]

## System tests  
Some tests may require software installation on the dev machine. Container can provide an elegant solution to avoid "It Works On My Machine" syndrome. If it's not possible, check if your system is compatible with the [host](https://github.com/actions/virtual-environments/blob/master/images/win). In our case, WebDriver versions should be checked.  
More info about [Selenium and DevOps](https://docs.microsoft.com/en-us/azure/devops/pipelines/test/continuous-test-selenium?view=azure-devops).

Test Plan bla