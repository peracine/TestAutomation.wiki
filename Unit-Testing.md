>Component testing (also known as unit or module testing) focuses on components that are separately testable.  
>ISTQB

## Test Double Patterns
Several kinds of Test Doubles exist.
Test Stubs are used to verify indirect inputs.
Test Spies and Mock Objects are used to verify indirect outputs.
Fake objects emulate the behavior of the real depended-on component, but with test-friendly characteristics.

### Test Stub
We replace a real object with a test-specific object that feeds the desired indirect inputs into the SUT.  
-Stub injecting valid indirect inputs into the SUT is called a **Responder**.  
-Stub injecting invalid indirect inputs or exception into the SUT is called a **Saboteur**.

[[images/UT_Stub.png]]

### Test Spy (Recording test stub)
We use a Test Double to capture the indirect output calls made to another component by the SUT for later verification by the test.  
-We can define the Test Spy as a separate class with a **Retrieval Interface** that exposes the recorded information (hard-coded, interface, inheritance, Decorator pattern...).  
-We can collapse the Test Spy and the Testcase Class into a single object called a **Self Shunt** (Loopback).

### Object Fake (Dummy)
We replace a component that the SUT depends on with a much lighter-weight implementation.  
Fake Object can replace a component, database, services...  

[[images/UT_Fake.png]]

### Object Mock
We replace an object on which the SUT depends on with a test-specific object that verifies it is being used correctly by the SUT. Recommended pattern for behavioural verification.  

[[images/UT_Mock.png]]

http://xunitpatterns.com/Test%20Double%20Patterns.html  
https://blog.pragmatists.com/test-doubles-fakes-mocks-and-stubs-1a7491dfa3da  


## Result Verification
### State Verification
We assert that the SUT and any objects it returns are in the expected state after we have exercised the SUT.
```C#
[Fact]
public void Add_TwoNumbers_ReturnsInt()
{
    //Arrange
    var calculator = new Calculator();
    //Act
    var result = calculator.Add(1, 2);
    //Assert
    Assert.Equal(3, result);
}
```
### Behaviour Verification
We focus our assertions on the indirect outputs (outgoing interfaces) of the SUT. This typically involves replacing the depended-on component with something that facilitates observing and verifying the outgoing calls.  
**Without mocking frameworks**  
+ Spy test pattern. ([Add_NewArticleCheckLog_ReturnsTrue](https://github.com/peracine/TestAutomation/blob/master/test/TAIntegration/Controllers/ArticlesControllerServerlessTests.cs#L54))

**With mocking frameworks** _(with MOQ)_
+ Verify, Verify*
+ Raise (if the interface has an ```event``` property) 
+ Callback (+ Self Shunt 
[AddArticle_CheckIfLogIsCalled_ReturnsVoid](https://github.com/peracine/TestAutomation/blob/master/test/TAUnit/Services/ArticlesServicesTests.cs#L47))
+ MOQ with strict behaviour (raise exception if a unregistered method is called)

http://xunitpatterns.com/Result%20Verification%20Patterns.html  
https://github.com/Moq/moq4/wiki/Quickstart