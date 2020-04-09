# Test Automation in C# / .Net Core 3
This demo shows how to test a web application at different levels. The following test methods will be explained:
+ Unit testing.
+ Integration testing.
+ Contract testing.
+ Functional testing.

## Presentation of the solution
### Front-end
+ Standard html page with ajax call with the javascript fetch method.

### Back-end
Texts controller with the following methods:
+ Get(id) [GET].
+ List(q) [POST].
+ Add(article) [POST]

Text services with the following methods:
+ Uppercase(text).
+ GetArticletAsync(id).
+ ListArticlesAsync(text).
+ AddArticleAsync(article).

Logservices with the following methods:
+ WriteAsync(text).

Text repository with the following methods:
+ GetArticletAsync(id).
+ ListArticlesAsync(text).
+ AddArticleAsync(article).