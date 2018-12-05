# 1. Warmup Questions
## c
HTTP is a stateless protocol. A stateless protocol does not require the server to retain information or status about each user for the duration of multiple requests.

But some web applications may have to track the user's progress from page to page, for example when a web server is required to customize the content of a web page for a user. Solutions for these cases include:

* the use of HTTP cookies.
* server side sessions,
* hidden variables (when the current page contains a form), and
* URL-rewriting using URI-encoded parameters, e.g., /index.php?session_id=some_unique_session_code.

## e
Started GET "/user_profiles/4/items/new" for 127.0.0.1 at 2018-12-05 16:31:09 -0500

Processing by ItemsController#new as HTML