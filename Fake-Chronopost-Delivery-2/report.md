# Fake Chronopost Delivery Notification (Case #2)

**Verdict:** True positive, low severity
**Sample:** [sample-9999.eml](sample-9999.eml)
**Email date:** 21 May 2026 · **Analyzed:** 28 Nov 2026 · **Analyst:** Youssef Touhami

> This is a practice investigation on a captured sample, not an incident from a live environment.

## The short version

An email pretending to be from Chronopost (a French parcel carrier) claims the recipient's package is held at a distribution center due to an incorrect address or unpaid €0.99 customs fee. It uses a fake "14 hours remaining" urgency and a "GLOBAL TRACKING SYSTEM / LOGISTICS EXPRESS" branding to push a click. The email has no attachment and no login form. The main link is flagged as phishing by 5 vendors (4 malware / 1 phishing) on VirusTotal. Authentication completely fails (SPF/DKIM/DMARC all `none`).

## What the email looks like

Subject: `Votre colis est bloqué au centre` — French for "Your package is blocked at the center." The display name is `Chronopost 📦`.

The HTML body is styled as a "LOGISTICS EXPRESS GLOBAL TRACKING SYSTEM" alert with a red header bar. It shows a fake tracking reference `#FR-9822-TK`, greets the recipient as `phishing@pot`, and claims an address error or unpaid €0.99 customs fee blocks delivery. The urgency line says "Expire dans 14 heures" (expires in 14 hours). The main button is a blue `RÉGLER MA LIVRAISON MAINTENANT` ("settle my delivery now"). The footer has an unsubscribe-style "Gérer mes préférences de livraison" link.

There's a tracking pixel at `https://kyempapu.org/track/?act=op&...` that fires when the email is opened. The plain-text part is empty — only HTML is present.

## Who sent it?

The display name says Chronopost, but the real `From` address is `no-reply@daxamybinkdfui` — a malformed address with no TLD. The envelope sender (in `Sender` header) is `6983baaef125cc1528f7e2f6-466@CZQXQTR3M5GVW1.com`, a randomly generated domain. `Reply-To` is `reply-X3EBAIOEXU90KK9AGXAJX4FJ@in2.getdrip.com`, a legitimate Drip marketing platform subdomain abused for reply routing. None of these tie to the real Chronopost.

On authentication checks:
- **SPF:** `none` (sender IP is 4.213.74.50, HELO `wtag.luminovia.it` does not designate permitted sender hosts)
- **DKIM:** `none` (message not signed)
- **DMARC:** `none` action=none (no DMARC policy, alignment fails because From domain has no TLD)

Microsoft's spam filter gave the email **SCL 9/9** (maximum spam confidence). The `X-Microsoft-Antispam-Mailbox-Delivery` header shows it was delivered to Junk (`RF:JunkEmail; OFR:SpamFilterAuthJ`).

## Where did it come from?

The sending IP is `4.213.74.50`, with HELO `wtag.luminovia.it`. This IP resolves to Level 3 / Lumen Technologies infrastructure. Both VirusTotal and AbuseIPDB show no prior reports for this IP — likely a one-time or low-use sender.

The HELO domain `wtag.luminovia.it` appears to be a compromised or disposable host. The envelope sender domain `CZQXQTR3M5GVW1.com` and From local-part `daxamybinkdfui` are algorithmically generated strings with no reputation history.

The `Reply-To` domain `in2.getdrip.com` belongs to Drip (a legitimate email marketing platform by ActiveCampaign), suggesting the actor abused a trial or compromised account for reply handling.

## What do the links do?

The email contains three tracked links sharing identical campaign parameters (`pid=1508_rd`, `uid=20`, `cmpid=0`, `ofid=5114`, `lid=466`, `cid=6983baaef125cc1528f7e2f6`):

1. **Open tracking (pixel):** `https://kyempapu.org/track/?act=op&...` — fires on email open
2. **Click-through (main button & header/logo):** `https://kyempapu.org/?act=cl&...` — the primary redirect
3. **Unsubscribe:** `https://kyempapu.org/?act=un&...` — standard unsubscribe-style link

This parameter structure indicates a **templated bulk phishing/spam tracking kit**, not a one-off page.

On VirusTotal, the click-through URL `kyempapu.org/?act=cl&...` is flagged by **5 vendors**: 4 as malware, 1 as phishing, plus 3 suspicious (2 suspicious / 1 spam). urlscan.io shows the site hosted in Australia; visiting it returns a blank page (no active payload at time of analysis).

No attachments. No credential-harvesting form in the email.

## What I didn't do

I didn't open the link in a browser, detonate it in a sandbox, or follow the redirect chain beyond the initial URL. I only checked reputation on VirusTotal and urlscan. The verdict is based on email content, header analysis, and link reputation — not on landing page behavior.

## Conclusion

True positive, low severity. The email impersonates Chronopost with a fake delivery notification, uses a €0.99 fee and 14-hour countdown to pressure a click, and the main link is flagged by 5 vendors. All authentication fails (SPF/DKIM/DMARC `none`), Microsoft already scored it SCL 9, and the link structure matches a bulk phishing/spam tracking kit. No credential form or malicious attachment present. The tracking pixel and click links likely serve as recon to confirm the mailbox is active.

**Actions:** Block sender IP `4.213.74.50`, block domains `CZQXQTR3M5GVW1.com`, `kyempapu.org`, and `daxamybinkdfui` (From local-part). Inform SOC and IT teams. No escalation needed.

## IOCs (clues you can search for or block)

| Type | Value | Note |
|---|---|---|
| Sender IP | `4.213.74.50` | Lumen/Level 3 infrastructure; HELO `wtag.luminovia.it`; no VT/AbuseIPDB hits |
| From address | `no-reply@daxamybinkdfui` | Malformed, no TLD, algorithmically generated |
| Envelope sender domain | `CZQXQTR3M5GVW1.com` | Randomly generated, one-time use, no reputation |
| Reply-To domain | `in2.getdrip.com` | Legitimate Drip (ActiveCampaign) platform, abused for reply routing |
| HELO domain | `wtag.luminovia.it` | Likely compromised/disposable host |
| URL (click) | `https://kyempapu.org/?act=cl&pid=1508_rd&uid=20&cmpid=0&ofid=5114&lid=466&cid=6983baaef125cc1528f7e2f6` | 5 VT detections (4 malware/1 phishing); bulk tracking kit |
| URL (tracking pixel) | `https://kyempapu.org/track/?act=op&pid=1508_rd&uid=20&cmpid=0&ofid=5114&lid=466&cid=6983baaef125cc1528f7e2f6` | Open tracking, same kit |
| URL (unsubscribe) | `https://kyempapu.org/?act=un&pid=1508_rd&uid=20&cmpid=0&ofid=5114&lid=466&cid=6983baaef125cc1528f7e2f6` | Unsubscribe link, same kit |
| Domain | `kyempapu.org` | Campaign landing/tracking domain, hosted in Australia |
| Subject line | `Votre colis est bloqué au centre` | |
| Tracking reference | `#FR-9822-TK` | Fake tracking number in email body |
| Campaign ID | `6983baaef125cc1528f7e2f6` | Appears in all tracked links (cid parameter) |