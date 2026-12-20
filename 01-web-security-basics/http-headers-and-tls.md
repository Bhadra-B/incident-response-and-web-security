## HTTP Security Headers & TLS Hygiene

A practical reference for hardening web responses, cookie attributes, and transport encryption.

---

## 1. Key HTTP Response Headers

| Header | Purpose | Example / Guidance |
| :--- | :--- | :--- |
| `Strict-Transport-Security` | Forces HTTPS and blocks downgrade attempts | `max-age=31536000; includeSubDomains` |
| `Content-Security-Policy` | Restricts script/style/frame sources to reduce XSS risk | Start in report-only mode before enforcing |
| `X-Content-Type-Options` | Stops MIME-type sniffing | `nosniff` |
| `X-Frame-Options` / CSP `frame-ancestors` | Mitigates clickjacking | `DENY` or explicit trusted origins |
| `Referrer-Policy` | Controls how much URL data leaks on navigation | `strict-origin-when-cross-origin` |

---

## 2. Cookie Security Flags

- **`HttpOnly`:** Blocks JavaScript (`document.cookie`) from reading session cookies.
- **`Secure`:** Ensures cookies are only transmitted over HTTPS.
- **`SameSite`:** Reduces CSRF exposure (`Lax` for typical sessions; `Strict` where appropriate).

---

## 3. TLS Checklist

- Prefer **TLS 1.2+** (disable SSLv3, TLS 1.0, and TLS 1.1).
- Verify certificate chains, SAN entries, and automated renewal before expiry.
- Redirect all `HTTP` traffic cleanly to `HTTPS` at the edge/reverse proxy.
