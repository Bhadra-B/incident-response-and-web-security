## Web Security Review: OWASP Top 10 Checklist

A concise defensive checklist for spotting and preventing common web application vulnerabilities during code reviews or authorized lab testing.

---

## Key Areas to Check

| Risk Category | What to Look For | Primary Fix |
| :--- | :--- | :--- |
| **Broken Access Control** | Accessing another user's data by changing IDs (IDOR), missing role checks | Enforce server-side authorization on every route |
| **Cryptographic Failures** | Plaintext passwords, weak hashes, sensitive data over HTTP | Use strong hashing (Argon2/bcrypt), enforce HTTPS |
| **Injection (SQL/XSS/Command)** | Unescaped user input placed directly into queries, HTML, or shell calls | Parameterized queries, output encoding, avoid shell execution |
| **Security Misconfiguration** | Default credentials, open directory listings, verbose stack traces | Harden defaults, disable debug mode in production |
| **Authentication Failures** | No rate limiting, weak session expiration, predictable tokens | Enforce MFA, lockouts/throttling, secure session flags |
| **Vulnerable Components** | Outdated frameworks, unpatched libraries, unused plugins | Maintain a dependency inventory and patch regularly |

---

## Quick Verification Notes

- Always test authorization with **both** a low-privilege account and an unauthenticated session.
- Never rely on client-side (JavaScript) validation alone for security decisions.
