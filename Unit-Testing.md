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



_xUnit Test Patterns Refactoring Test Code - Addison Wesley. Chap. Test Double Patterns. _

## Behaviour Verification 
## State Verification

