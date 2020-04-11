# Test Automation in C# / .Net Core 3
This demo shows how to test a web application at different levels. The following test methods will be explained:
+ Unit testing.
+ Integration testing.
+ Contract testing.
+ Functional testing.

## Presentation of the solution
### Front-end
+ Standard html page with ajax call using the javascript fetch method.

### Back-end
Article controller with the following methods:
+ Get(id) [GET].
+ List(q) [POST].
+ Add(article) [POST].

Article services with the following methods:
+ Uppercase(text).
+ GetArticletAsync(id).
+ ListArticlesAsync(text).
+ AddArticleAsync(article).

Log services with the following methods:
+ WriteAsync(text).

Article repository with the following methods:
+ GetArticleAsync(id).
+ ListArticlesAsync(text).
+ AddArticleAsync(article).

## Diagram
[[images/TestAutomation_Diagram.png]]