## Phishing Triage Writeup: Suspicious Credential-Harvest Email

A simulated incident-response walkthrough covering how a reported phishing email was analyzed, scoped across the organization, and contained.

---

## 1. Incident Summary

- **Severity:** Medium (escalates to High if credentials were submitted)
- **Vector:** Spoofed "IT Password Reset Required" email containing a shortened external link
- **Reporter:** Internal staff member who flagged the message before entering credentials

---

## 2. Email Header & Content Analysis

- **Sender Mismatch:** Display name claimed `IT Support`, while the `Return-Path` and sending domain pointed to an unrelated lookalike domain.
- **Authentication Checks:** Reviewed `SPF`, `DKIM`, and `DMARC` results in the raw headers (`fail` on SPF/DMARC alignment).
- **URL Inspection (Without Visiting Directly):** Expanded the link safely in an isolated tool/sandbox and confirmed it redirected to a fake login form.
- **Urgency Cues:** Message demanded action within 2 hours to avoid account lockout—a classic social-engineering pressure tactic.

---

## 3. Scoping & Containment

1. Searched mail gateway logs for identical sender addresses, subjects, or URLs to see who else received the message.
2. Quarantined/purged matching emails from user inboxes.
3. Checked proxy/firewall logs to confirm whether any internal host actually clicked the link or reached the landing domain.
4. Blocked the sending domain and destination URL at the mail filter and web proxy.

---

## 4. Account Remediation (If Clicked)

- Reset the user's password immediately and revoke all active sessions/refresh tokens.
- Verify MFA enrollment and review recent sign-in logs for unfamiliar IPs or inbox forwarding rules.

---

## 5. Preventive Takeaway

Clear reporting channels, strict DMARC enforcement, and MFA turn phishing attempts from potential breaches into quick, routine cleanups.
