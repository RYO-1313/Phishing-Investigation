# Brazilian Toll Road Phishing (DETRAN Impersonation)

**Verdict:** True Positive — High Confidence, Escalated to L2 SOC
**Sample:** [sample-8550.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8550.eml)
**Email date:** 9 Jun 2026 · **Analyzed:** 9 Jun 2026 · **Analyst:** Youssef Touhami

> This is a practice investigation on a captured sample, not an incident from a live environment.

## The short version

An email impersonating DETRAN, Brazil's national vehicle and traffic authority, warns the recipient of an unpaid toll charge and threatens fines, license point deductions, and vehicle restrictions. The language is urgent and authoritative, built to pressure the recipient into clicking a payment link without stopping to think. Header analysis, sender reputation checks, and URL detonation confirmed it as a phishing attempt targeting Portuguese-speaking victims to harvest payment credentials.

## What the email looks like

The email is written entirely in Portuguese. The subject and body use urgent, authoritative language: "URGENT NOTICE", "CHECK YOUR LICENSE PLATE NOW", threatening fines, license points, vehicle restrictions, and debts forwarded to DETRAN. It impersonates a real government body (DETRAN) to make the threat feel legitimate.

The email contains a payment link built to look legitimate at a glance — it opens with "office.com" to fool a recipient reading quickly. The actual destination is a Google Cloud Run application (`southamerica-east1.run.app`), meaning the attacker is abusing trusted cloud hosting to serve the phishing page and slip past URL reputation filters.

No attachment. The main link is the payment URL.

## Who sent it?

The sender domain is `616305pedagiodigital` — it has no top-level domain. A legitimate domain has to end in `.com`, `.gov`, `.br`, or similar. This one can't be registered, verified, or traced, which looks like a deliberate move to block domain reputation lookups.

On authentication checks (via MXToolbox):
- **SPF:** `none`
- **DKIM:** `none`
- **DMARC:** `none`

A legitimate government or institutional sender will always have SPF, DKIM, and DMARC configured. All three checks coming back empty means there's no way to verify this email came from who it claims. Any email failing all three should be treated as suspicious right away.

## Where did it come from?

The originating IP is `162.243.92.6` (DigitalOcean, LLC, United States). AbuseIPDB shows no abuse reports on record — an unrated IP doesn't mean it's clean; it means the attacker is likely using fresh or rotated infrastructure specifically to dodge reputation-based blocking.

More telling: the IP traces to a US-based DigitalOcean server, while the email is written entirely in Portuguese and impersonates a Brazilian government agency. That geographic and linguistic mismatch is a strong sign the origin is spoofed.

## What do the links do?

The attached payment URL was submitted to VirusTotal for multi-engine analysis. **11 security engines flagged it as phishing.**

The URL is built to look legitimate at a glance — it opens with "office.com" to fool a recipient reading quickly. The actual destination is a Google Cloud Run application (`southamerica-east1.run.app`), meaning the attacker is abusing trusted cloud hosting to serve the phishing page and slip past URL reputation filters.

No attachments. The email body contains the malicious link directly.

## Social engineering

Beyond the technical indicators, the email leans on three pressure tactics:

| Technique | Example from email | Effect |
|-----------|--------------------|--------|
| Urgency | "URGENT NOTICE", "CHECK YOUR LICENSE PLATE NOW" | Forces a snap decision, no time to think |
| Authority | Impersonates DETRAN, a real government body | Makes the threat feel legitimate |
| Penalty/fear | Warnings of fines, license points, vehicle restrictions, debts forwarded to DETRAN | Creates fear of real consequences to override caution |

## What I didn't do

I didn't open the link in a browser or detonate it in a sandbox. I only checked it on VirusTotal and analyzed the header via MXToolbox. The verdict is based on email content, header analysis, and link reputation — not on landing page behavior or credential submission testing.

## Conclusion

True Positive, high confidence. Escalated to L2 SOC. Multiple high-severity technical indicators combined with confirmed phishing detections on VirusTotal and deliberate social engineering language, with no legitimate explanation for any of the observed signals.

**Actions:** Block sender IP `162.243.92.6`, block the payment URL and `southamerica-east1.run.app` subdomain, user contacted, team informed, URL blocked at proxy/firewall.

## IOCs (clues you can search for or block)

| Type | Value | Note |
|---|---|---|
| Sender IP | `162.243.92.6` | DigitalOcean, LLC (US); no AbuseIPDB reports — fresh/rotated infrastructure |
| Sender domain | `616305pedagiodigital` | No TLD, unregisterable, deliberate reputation evasion |
| URL | Payment link (starts with `office.com`, redirects to `southamerica-east1.run.app`) | 11 VT engines flag as phishing; Google Cloud Run abuse |
| Domain | `southamerica-east1.run.app` | Google Cloud Run — trusted cloud hosting abused for phishing |
| Subject line | (Portuguese urgent notice about unpaid toll) | |
| MITRE ATT&CK | T1566.002 — Phishing: Spearphishing Link | |