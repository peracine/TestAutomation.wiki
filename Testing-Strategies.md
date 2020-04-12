## Testing Pyramid
[[images/TestPyramid.png]]
Avoid "Ice-cream cone" pattern.
Manual testing is cost and time-consuming and should be reserved for complex cases or when tasks are too difficult to automate. In some cases (legacy application, obscure integration...) manual testing cannot be avoided.

High level tests are subject to break easily and should be run as frequently as unit tests.

https://martinfowler.com/articles/practical-test-pyramid.html

## Test Planning and Estimation
[[images/KentBeck_Coverage.png]]

Deciding what and how to test should be discussed during the Test Planning and depends mostly of:
+ Objectives
+ Risks
+ Time
+ Resources
+ Budget 

-**Unit tests** should test non-trivial code paths including happy path / edge cases and they shouldn't be tied to the implementation too closely.  
-**Integration tests** should test particularly boundaries involving serialization/deserialization such as: database, API, message queuing, access to external files...  
-**Functional tests** ensure the solution meets the requirements. Fragile parts of the application should be included in the test suite.

https://www.istqb.org/downloads/category/2-foundation-level-documents.html

