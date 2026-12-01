# is2350-rest

**1. What does REST stand for according to the RESTful API Principles section?**

- A) Representational State Transfer
- B) Remote Execution State Transport
- C) Resource Endpoint State Transmission
- D) Representational Server Transaction

**2. How is statelessness defined in RESTful API Principles?**

- A) Every HTTP request from a client must contain all the information necessary for the server to understand and process it, and the server stores no client session context
- B) The server keeps a persistent WebSocket session open for every client request
- C) Client requests omit authentication and parameters because the server remembers previous calls
- D) All database state is stored exclusively in browser cookies

**3. Which URL format exemplifies Resource-Based URLs in the presentation?**

- A) /api/students instead of /api/getStudents
- B) /api/getStudents instead of /api/students
- C) /students/action?type=fetchAll
- D) /rpc/v1/students.list

**4. How do PUT and PATCH differ according to the HTTP Verbs section?**

- A) PUT replaces completely; PATCH updates fields partially
- B) PUT updates fields partially; PATCH replaces completely
- C) PUT creates a new resource; PATCH deletes a resource
- D) Both PUT and PATCH only read resources

**5. Which HTTP status codes represent client-side errors according to the Standard Status Codes section?**

- A) 400 Bad Request / 404 Not Found
- B) 200 OK / 201 Created
- C) 500 Internal Server Error
- D) 204 No Content / 302 Found

**6. In the GET /api/todos route handler, how does it filter todos when the completed query parameter is provided?**

- A) const isCompleted = completed === 'true'; todos.filter(t => t.completed === isCompleted)
- B) todos.filter(t => t.completed === Boolean(completed)) without string comparison
- C) todos.filter(t => t.id === parseInt(completed, 10))
- D) todos.map(t => !t.completed)

**7. What status code and JSON body does GET /api/todos/:id return when no matching todo is found?**

- A) Status 404 with { error: 'To-do item not found' }
- B) Status 400 with { error: 'Invalid ID' }
- C) Status 200 with null
- D) Status 500 with { error: 'Not found' }

**8. What status code and default completed value are used when a new todo is created in POST /api/todos?**

- A) Status 201 with completed set to false
- B) Status 200 with completed set to true
- C) Status 204 with completed set to false
- D) Status 201 with completed set to true

**9. In DELETE /api/todos/:id, how is the item removed and what response is sent on success?**

- A) todos.splice(index, 1) followed by res.status(204).end()
- B) todos.pop() followed by res.status(200).json({ deleted: true })
- C) delete todos[index] followed by res.status(201).send()
- D) todos.filter(...) followed by res.status(404).end()

