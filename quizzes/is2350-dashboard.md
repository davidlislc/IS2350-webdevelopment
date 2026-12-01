# is2350-dashboard

**1. Which parameterized SQL query is shown for authenticating a user in the login process?**

- A) SELECT id, username, role FROM users WHERE username = ? AND password = ?
- B) SELECT * FROM users WHERE email = ? AND token = ?
- C) SELECT id, role FROM access_request WHERE userid = ?
- D) SELECT username FROM users WHERE id = 1

**2. Which command stops Docker Compose and removes its volumes before restarting in detached mode?**

- A) docker compose down -v followed by docker compose up -d
- B) docker compose stop followed by docker compose rm
- C) docker compose down --rmi all followed by docker compose ps
- D) docker compose restart -v

**3. Which demo credentials are shown on the login screen for a standard user and an admin role?**

- A) username=user1, password=password1 (or admin for admin role)
- B) username=admin, password=admin123
- C) username=demo, password=demo
- D) username=root, password=root_password

**4. What message appears on the Access Request Dashboard when there are no access requests?**

- A) No access requests found
- B) Empty queue
- C) No items available
- D) Create your first request

**5. How is the JWT token extracted from the Authorization header in authenticateJWT?**

- A) const token = authHeader.split(' ')[1];
- B) const token = authHeader.slice(0, 6);
- C) const token = req.cookies.token;
- D) const token = req.query.bearer;

**6. In App.jsx, how is userInfo initialized from localStorage?**

- A) const stored = localStorage.getItem('userInfo'); return stored ? JSON.parse(stored) : null;
- B) JSON.parse(localStorage.getItem('token'))
- C) localStorage.getItem('role')
- D) sessionStorage.getItem('userInfo')

**7. When token && userInfo is truthy in App.jsx, which props are passed to AccessRequestDashboard?**

- A) userRole={userInfo.role}, userId={userInfo.id}, and userEmail={userInfo.email}
- B) token={token} and username={username}
- C) role={role} and requests={requests}
- D) onLogout={handleLogout} only

**8. What does useEffect(() => { loadRequests(); }, []); do with the empty dependency array []?**

- A) Runs loadRequests once when the component first mounts
- B) Runs loadRequests after every single render
- C) Runs only when userId changes
- D) Prevents loadRequests from ever executing

**9. How does a dependency array like [userId] differ from an empty dependency array [] in useEffect?**

- A) An array with [userId] runs on mount and whenever userId changes, whereas [] runs only once on initial mount
- B) An array with [userId] runs only on unmount, whereas [] runs on every keystroke
- C) An empty array [] runs whenever state changes, whereas [userId] never runs on mount
- D) Both behave identically in all renders

**10. In loadRequests, how is the array of requests extracted from the data returned by accessRequestService.getRequests()?**

- A) setRequests(data.access_requests || []);
- B) setRequests(data.user_requests);
- C) setRequests(data.rows[0]);
- D) setRequests(JSON.parse(data));

**11. How is conditional rendering with && used to display a dismissible success alert when success is truthy?**

- A) {success && (<div className="alert alert-success alert-dismissible fade show" role="alert">{success}<button type="button" className="btn-close" onClick={() => setSuccess('')}></button></div>)}
- B) {success ? <p>{success}</p> : <p>Error</p>}
- C) {if (success) { return <div>{success}</div>; }}
- D) {success || <div className="alert alert-success"></div>}

