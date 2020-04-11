## Test Double Patterns
Several kinds of Test Doubles exist.
Test Stubs are used to verify indirect inputs.
Test Spies and Mock Objects are used to verify indirect outputs.
Fake objects emulate the behavior of the real depended-on component, but with test-friendly characteristics.

### Test Stub
We replace a real object with a test-specific object that feeds the desired indirect inputs into the SUT.  
-Stub injecting valid indirect inputs into the SUT is called a **Responder**.  
-Stub injecting invalid indirect inputs or exception into the SUT is called a **Saboteur**.

### Test Spy (Recording test stub)
We use a Test Double to capture the indirect output calls made to another component by the SUT for later verification by the test.  
-We can define the Test Spy as a separate class with a **Retrieval Interface** that exposes the recorded information (hard-coded, interface, inheritance, Decorator pattern...).  
-We can collapse the Test Spy and the Testcase Class into a single object called a **Self Shunt**.

### Test Mock
We replace an object on which the SUT depends on with a test-specific object that verifies it is being used correctly by the SUT. Recommended pattern for behavioural verification.

### Fake Object (Dummy)
We replace a component that the SUT depends on with a much lighter-weight implementation. Fake Object can replace a component, database, services...


_xUnit Test Patterns Refactoring Test Code - Addison Wesley. Test Double Patterns_

## Behaviour Verification 
## State Verification

