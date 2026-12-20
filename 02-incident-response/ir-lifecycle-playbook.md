## Incident Response (IR) Lifecycle Playbook

A concise, repeatable workflow covering the core phases of handling a security incident from preparation through post-incident review.

---

## 1. Preparation
- Maintain up-to-date asset inventories, network diagrams, and contact trees.
- Ensure centralized logging (auth, firewall, DNS, web) is enabled with **UTC/NTP** time sync.
- Keep offline backups and clean baseline images ready before an incident occurs.

---

## 2. Detection & Analysis
- Validate alerts by correlating timestamps across logs (endpoint, network, identity).
- Determine **who, what, when, and where**: affected hosts/accounts, initial vector, and blast radius.
- Record all findings and hashes in a timestamped incident log to preserve evidence.

---

## 3. Containment
- **Short-term:** Isolate compromised hosts from internal VLANs, disable/revoke suspicious accounts or sessions, and block malicious IPs/domains at the firewall.
- **Long-term:** Apply temporary firewall rules or segmenting ACLs while preparing a permanent fix.

---

## 4. Eradication & Recovery
- Remove malware, unauthorized scripts, rogue SSH keys, and persistence mechanisms (cron/scheduled tasks).
- Patch the exploited vulnerability, rotate compromised credentials/API keys, and restore from verified clean backups.
- Monitor recovered systems closely for re-infection or recurring alerts.

---

## 5. Lessons Learned
- Hold a blameless post-incident review within a few days of closure.
- Document root cause, what slowed triage down, and concrete detection/prevention updates for the future.
