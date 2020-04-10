# Concepts
## Test Automation Manifesto

+ Concise: As simple as possible and no simpler. 
+ Self Checking: Test reports its own results.
+ Repeatable: Test can be run many times in a row without human intervention.
+ Robust: Test produces same result now and forever.
+ Sufficient: Tests verify all the requirements of the software being tested.
+ Necessary: Everything in each test contributes to the specification of desired behavior.
+ Clear: Every statement is easy to understand.
+ Efficient: Tests run in a reasonable amount of time.
+ Specific: Each test failure points to a specific piece of broken functionality.
+ Independent: Each test can be run by itself (...) in any order.
+ Maintainable: Tests should be easy to understand and modify and extend.
+ Traceable: To and from the code it tests and to and from the requirements.

http://xunitpatterns.com/~gerard/xpau2003-test-automation-manifesto-paper.pdf

## Test Levels
**Component Testing**: focuses on components that are separately testable.  
**Integration Testing**: focuses on interactions between components or systems.  
**System Testing**: focuses on the behavior and capabilities of a whole system.  
**Acceptance Testing**: like system testing, typically focuses on the behavior and capabilities of a whole system. Usually done by testers, stakeholders or clients.

https://www.istqb.org/downloads/send/2-foundation-level-documents/281-istqb-ctfl-syllabus-2018-v3-1.html

## Test Types
**Functional Testing**: Tests that evaluate functions that the system should perform. Functional tests should be performed at all test levels.  
**Non-functional Testing**:  Evaluates characteristics of systems and software specified in the standard ISO/IEC 25010 such as: performance, compatibility, usability, reliability, security, maintainability

https://iso25000.com/index.php/en/iso-25000-standards/iso-25010

## Test Pyramid
[[images/testPyramid.png]]

https://martinfowler.com/articles/practical-test-pyramid.html