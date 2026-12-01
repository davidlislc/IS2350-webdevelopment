# is2350-userlogin

**1. Which command installs the cors package and which configuration enables CORS for http://localhost:3000 with credentials?**

- A) npm install cors and app.use(cors({origin: 'http://localhost:3000', credentials: true}))
- B) npm install cors-policy and app.use(cors('*'))
- C) npm install express-cors and app.enableCors()
- D) npm install helmet and app.use(helmet.cors())

**2. Which commands start the React frontend project in the IS2350 web development repository?**

- A) npm install and npm run dev
- B) npm build and npm start
- C) npx create-vite and npm test
- D) npm init and npm deploy

**3. What is the general syntax of React's useState hook?**

- A) const [stateVariable, setStateFunction] = useState(initialValue);
- B) const stateVariable = useState(initialValue, setStateFunction);
- C) let [stateVariable] = createState(initialValue);
- D) const { stateVariable, setStateFunction } = state(initialValue);

**4. How is the token state variable initialized using useState?**

- A) useState(() => localStorage.getItem('token'))
- B) useState(sessionStorage.getItem('jwt'))
- C) useState(document.cookie)
- D) useState(true)

**5. What happens in React whenever a state variable changes?**

- A) React automatically re-renders the component
- B) React reloads the entire browser page
- C) React writes the state to MySQL automatically
- D) React clears localStorage

**6. According to the Key Rules for Managing State, how should state be updated and how are functional updates written?**

- A) Never mutate state directly (only the setter triggers rendering), using functional updates like setCount(prevCount => prevCount + 1)
- B) Mutate state variables directly and call forceUpdate() manually
- C) Assign directly to useState without a setter function
- D) Update state only inside setTimeout callbacks

**7. In handleSubmit, what three steps happen initially before the fetch request?**

- A) e.preventDefault(), setError(''), and setLoading(true)
- B) e.stopPropagation(), setLoading(false), and localStorage.clear()
- C) setToken(null), setMessage(''), and window.location.reload()
- D) fetch(LOGIN_URL), setPassword(''), and return

**8. In the login fetch call, which HTTP method, header, and body are sent to LOGIN_URL?**

- A) method: 'POST', headers: { 'Content-Type': 'application/json' }, and body: JSON.stringify({ username, password })
- B) method: 'GET', headers: { 'Accept': 'text/html' }, and body: { username, password }
- C) method: 'PUT', headers: { 'Authorization': 'Bearer' }, and body: username + password
- D) method: 'PATCH', headers: { 'Content-Type': 'application/x-www-form-urlencoded' }, and body: null

**9. Upon a successful login response, how is the token saved and which state setters are called?**

- A) localStorage.setItem('token', data.token), setToken(data.token), setMessage(data.message), and setPassword('')
- B) sessionStorage.setItem('jwt', data.token), setUsername(''), and setError('Success')
- C) localStorage.removeItem('token'), setToken(null), and setLoading(true)
- D) document.cookie = data.token and setCount(1)

**10. When token is truthy, what UI elements are rendered in the logged-in view?**

- A) A heading with message || 'Logged in', a paragraph showing Token: {token}, and a 'Log out' button calling handleLogout
- B) A Username and Password form with a 'Login' button
- C) A red 'Failed to fetch' alert box only
- D) A table of user_requests rows

**11. What are the required columns of the user_requests table and main deliverables in the assignment?**

- A) Columns: userid, request type (int), request detail (varchar/small text), request status (int), request note (varchar/small text), process time (timestamp); plus CRUD endpoints, admin and normal user roles, and a dashboard showing all requests
- B) Columns: id, username, password, and role; plus a static HTML homepage only
- C) Columns: token, expires_in, and created_at; plus a Postman collection export only
- D) Columns: request_id, email, and approved_by; plus a read-only guest view only

