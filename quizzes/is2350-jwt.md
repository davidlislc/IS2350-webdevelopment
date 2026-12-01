# is2350-jwt

**1. What is API authentication according to the presentation?**

- A) The process of verifying the identity of clients accessing your Node.js APIs
- B) The process of encrypting database tables at rest
- C) The process of compressing HTTP response payloads
- D) The process of load balancing traffic across servers

**2. Which items are listed as Security Benefits of API authentication?**

- A) Access Control, Data Protection, and Identity Verification
- B) Usage Analytics, Monetization, and Compliance
- C) Caching, Compression, and Failover
- D) Schema Migration, Indexing, and Sharding

**3. Which items are listed as Business Benefits of API authentication?**

- A) Usage Analytics, Monetization, and Compliance
- B) Access Control, Data Protection, and Identity Verification
- C) Virtual DOM diffing and Hot Module Replacement
- D) Automated container orchestration

**4. According to the Authentication Methods Overview table, what are the Complexity and Security Level for JWT (Token-Based)?**

- A) Complexity: Medium; Security Level: High
- B) Complexity: Low; Security Level: Medium
- C) Complexity: Low; Security Level: Low-Medium
- D) Complexity: High; Security Level: Very High

**5. According to the Authentication Methods Overview table, which method has High complexity and Very High security level?**

- A) OAuth 2.0
- B) Session-Based
- C) JWT (Token-Based)
- D) API Keys

**6. Why is JWT ideal for stateless API architecture and microservices?**

- A) Unlike session-based authentication, it doesn't require a server to store session data and is compact and self-contained
- B) It stores all user passwords in plain text inside browser URLs
- C) It forces every request to open a sticky server session
- D) It eliminates the need for cryptographic signatures

**7. What are the three parts of a JWT?**

- A) Header, payload, and signature
- B) Key, value, and expiration
- C) Client, server, and database
- D) Method, path, and status

**8. In the JWT Authentication Flow diagram, how does the client send the token on subsequent requests?**

- A) In the Authorization header as 'Bearer <token>'
- B) In a URL query string named ?jwt=
- C) Inside an HTML <meta> tag
- D) As a plain text body parameter on GET requests

**9. What does the JWT header typically specify?**

- A) The type of token (JWT) and the signing algorithm being used, such as HMAC SHA256 or RSA
- B) The user's database password hash and role permissions
- C) The SQL query used to fetch user records
- D) The TCP port number of the API server

**10. What does the JWT payload contain?**

- A) Claims, which are statements about an entity (typically the user) and additional data
- B) Only the secret signing key
- C) Raw binary image bytes
- D) Express middleware routing tables

**11. How is the signature part created in JWT?**

- A) By signing the encoded header, encoded payload, and a secret using the algorithm specified in the header (such as HMACSHA256)
- B) By compressing the payload with gzip without a secret
- C) By Base64-decoding the user's password
- D) By hashing only the HTTP status code

**12. In the authenticateJWT middleware, what status code and message are returned when jwt.verify throws an error?**

- A) Status 403 with { message: 'Invalid or expired token' }
- B) Status 401 with { message: 'Authorization header missing' }
- C) Status 500 with { message: 'Token verification failed' }
- D) Status 400 with { message: 'Malformed token' }

**13. In the authenticateJWT middleware, where is the verified decoded token attached before calling next()?**

- A) req.user = decoded;
- B) res.locals.user = decoded;
- C) req.session.user = decoded;
- D) global.user = decoded;

