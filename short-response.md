# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A server is a computer or program that listens for requests from clients (like a browser) and sends back responses. It acts as the “provider” of data or services, such as sending a webpage or returning API data. The HTTP request-response cycle starts when a client sends a request to a server. The request includes a method (like GET to retrieve data or POST to send data), an endpoint (the URL path, such as /api/users), headers (extra information like content type), and sometimes a body (data being sent, like form input). The server processes this request and sends back a response, which includes a status code (like 200 for success or 404 for not found), headers (metadata about the response), and a body (the actual data, such as JSON or HTML). An analogy is ordering food at a restaurant. The request is like placing your order: the method is how you order (dine-in vs takeout), the endpoint is the specific menu item, headers are special instructions (like “no onions”), and the body is the full order details. The server is the kitchen, which prepares your food. The response is what you receive: the status code is whether your order was successful, the headers are details like packaging or receipt info, and the body is the actual food you ordered.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

Controllers are functions that handle the logic for an endpoint and send a response back to the client. Middleware functions run during the request-response cycle and can log information, modify the request or response, or pass control to the next function using next(). Middleware typically runs before controllers and prepares the request. The controller then processes the request and returns the final response. A common example of when middleware is useful is logging requests. For instance, you can create middleware that logs every incoming request’s method, URL, and timestamp. This is useful because it runs for every request before it reaches your route handlers. It helps you debug issues, track traffic, and see what endpoints are being used without adding logging code inside every controller. Middleware is ideal here because it handles a cross-cutting concern (logging) in one place instead of repeating the same logic in multiple routes.

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

It is unsafe to call a third-party API directly from frontend JavaScript because the API key must be included in the client-side code, which is visible to anyone using the application. A malicious user could inspect the network requests or view the source code in the browser to find the API key. Once they have the key, they could use it to make their own requests to the API, potentially exceeding usage limits or causing the owner to be charged. This exposes the application to abuse and unauthorized access. The proxy server strategy involves sending requests from the frontend to your own backend server instead of directly to the third-party API. The backend server stores the API key securely and makes the request to the external API on behalf of the client. The server then returns the data to the frontend without exposing the key. This allows the application to use APIs that require keys while keeping sensitive credentials hidden from users. An environment variable is a value stored outside the source code that can be accessed by the application at runtime. API keys are stored in a .env file so they are not hardcoded into the codebase and can remain private. The .gitignore file prevents the .env file from being committed to GitHub, which protects the key from being publicly exposed. If the .env file were accidentally committed, anyone could access the API key and misuse it, potentially leading to security risks or unexpected costs.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

First, I would check if the correct route is defined in the Express server. For example, the server must have something like app.patch('/api/bookmarks/:id', controller). If the route is missing or the path is slightly different (/api/bookmark/1 instead of /api/bookmarks/1), Express will not find a match and will return a 404 error. Second, I would verify that the HTTP method is correct. If the server is expecting a PATCH request but the route was defined using app.put() or app.post(), the request will not match the route. Express routes are method-specific, so even if the URL is correct, using the wrong method will result in a 404. Third, I would check the order of middleware and routes, especially the catch-all 404 handler. If a catch-all route like app.use((req, res) => res.status(404)) is placed before the PATCH route, it will intercept the request before it reaches the correct handler. This would cause every request after it to return a 404, even if the route is properly defined.