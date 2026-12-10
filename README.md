Burp Suite – Intercept and Modify Requests

What I Did

- Used Burp Suite in Kali Linux.
- Intercepted a login request in my local lab.
- Examined and modified a test request.
- Tested server-side validation.
- Verified that invalid requests were rejected after the fix.

How to See It

1. Open Burp Suite.
2. Go to Proxy → Intercept.
3. Open the local lab application.
4. Submit a test login request.
5. Observe the intercepted request and server response.

What I Learned

- How HTTP login requests work.
- How Burp Suite intercepts requests.
- How request parameters can be modified.
- Why server-side validation is important.
- How proper validation prevents unauthorized changes.

Security Fix

The server must validate all input values and enforce authentication and authorization checks.

Result

Successfully demonstrated request interception and the importance of server-side validation in a controlled lab.
