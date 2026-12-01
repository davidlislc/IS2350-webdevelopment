# is2350-troubleshooting

**1. What does a 500 Internal Server Error indicate, and which two basic practices are recommended to address it?**

- A) The server encountered an unexpected runtime condition that prevented it from fulfilling the request; add logging and try/catch
- B) The client is authenticated but lacks permissions; clear browser cookies and reload
- C) The requested route does not exist on the server; update CSS styles
- D) The client sent too many requests in a short window; disable CORS

**2. Which items are listed among the Common Root Causes of 500 Internal Server Errors?**

- A) Unhandled Exceptions & Rejected Promises, Null or Undefined Property Access, Database Connection Failures, and Third-Party API Outages
- B) Missing Content-Type header, CSS class naming conflicts, and unused React hooks
- C) Browser extension cache, localStorage quota limits, and font rendering issues
- D) Query parameter sorting, HTML indentation, and inline style camelCasing

**3. What is the distinction between 401 Unauthorized and 403 Forbidden?**

- A) 401 Unauthorized means missing or invalid authentication, while 403 Forbidden means authenticated but lacking permissions
- B) 401 Unauthorized means authenticated but lacking permissions, while 403 Forbidden means malformed JSON syntax
- C) 401 Unauthorized means too many requests, while 403 Forbidden means database connection failure
- D) 401 Unauthorized means resource does not exist, while 403 Forbidden means third-party API outage

**4. What do status codes 400 Bad Request, 404 Not Found, and 429 Too Many Requests represent?**

- A) 400: Malformed syntax or validation failure; 404: Resource or route does not exist; 429: Too Many Requests
- B) 400: Server crash; 404: Forbidden role; 429: Database timeout
- C) 400: Missing token; 404: CORS error; 429: Successful creation
- D) 400: Redirect; 404: Internal server error; 429: Bad gateway

**5. Which of the following is listed as a common root cause of a 400 Bad Request?**

- A) Malformed JSON Payloads, Validation failures on the Node.js backend, Missing or Incorrect Headers (such as Content-Type: application/json), and Query Parameter Mismatches
- B) Expired TLS certificates on the database server only
- C) Missing <StrictMode> wrapper in main.jsx
- D) Using arrow functions instead of named functions

**6. How can a missing or incorrect header cause a 400 Bad Request?**

- A) Missing Content-Type: application/json can cause the server to misinterpret the body format
- B) Missing Accept-Encoding causes the database to drop tables
- C) Missing Host header prevents React from rendering JSX
- D) Missing Cache-Control disables HTTPS

**7. How do you trace authentication and token failures (401 & 403) in the browser?**

- A) Open browser DevTools -> Network, click the failing request, and inspect request headers to verify whether Authorization: Bearer <token> is present
- B) Clear the Vite dev server cache and restart PostgreSQL
- C) Inspect only the Elements tab for inline styles
- D) Disable JavaScript in browser settings

**8. What distinction is highlighted when handling 404 resource and route misses?**

- A) A route miss when the React requested URL path does not match any Node.js server route, versus a database 404 when the route exists but querying for an ID returns an empty result
- B) A 404 always means the client sent an invalid password
- C) A 404 only happens when CORS headers are missing
- D) A database 404 means the server ran out of memory

**9. Which topic is listed under Network & Full-Stack Integration troubleshooting?**

- A) CORS & Environment Mismatches
- B) CSS Grid & Flexbox Alignment
- C) SQL Index Defragmentation
- D) WebAssembly Memory Paging

**10. When troubleshooting React requests in Developer Tools -> Network tab, what should you check in the Headers, Payload, and authorization checks?**

- A) Check Headers for Content-Type: application/json, check Payload/Request for the exact JSON data sent by the frontend, and check the authorization token
- B) Check only the Console tab for CSS warnings
- C) Check only the Security tab for SSL cipher suites
- D) Check localStorage for database connection strings

**11. Which cURL command is shown to isolate and test a POST endpoint at http://localhost:5000/api/users?**

- A) curl -X POST http://localhost:5000/api/users -H "Content-Type: application/json" -d '{"email":"test@example.com","age":25}'
- B) curl -X GET http://localhost:5000/api/users --data-raw "email=test"
- C) curl -X DELETE http://localhost:5000/api/users/1
- D) curl -I http://localhost:5000/api/users

**12. What should you do if an API endpoint fails in both cURL and Postman?**

- A) Fix the API
- B) Reinstall the browser's React Developer Tools extension
- C) Change the React component's key prop
- D) Add more CSS classes to index.html

**13. For which browsers is React Developer Tools noted as available?**

- A) Chrome, Firefox, and Edge
- B) Safari and Internet Explorer only
- C) Opera Mini and Lynx only
- D) Built exclusively into VS Code without a browser

**14. Which two new tabs appear in Developer Tools after installing React Developer Tools?**

- A) Components and Profiler
- B) Network and Sources
- C) Application and Memory
- D) Security and Lighthouse

**15. Which capabilities are listed for the Components tab in React Developer Tools?**

- A) Inspecting Props, State, and Hooks; Live Editing; and Targeting Elements on the Page
- B) Recording SQL execution plans and indexing tables
- C) Managing Docker containers and Kubernetes pods
- D) Signing JWT tokens and rotating secrets

