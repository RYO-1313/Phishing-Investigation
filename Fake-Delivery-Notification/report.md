# Fake Delivery Notification (Chronopost Impersonation)

**Verdict:** True Positive — Low Risk (Recon / Bulk Spam Campaign)
**Sample:** [sample-8600.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8600.eml)
**Email date:** 18 May 2026 · **Analyzed:** 11 Aug 2026 · **Analyst:** Youssef Touhami

> This is a practice investigation on a captured sample, not an incident from a live environment.

## The short version

An email impersonating Chronopost (a French parcel carrier) claims the recipient's package is held due to an incorrect address or unpaid €0.99 customs fee. It uses a fake "14 hours remaining" urgency and "GLOBAL TRACKING SYSTEM / LOGISTICS EXPRESS" branding to push a click. The email has no attachment and no login form. All authentication fails (SPF/DKIM/DMARC all `none`), Microsoft's filter already scored it SCL 9/9, and the link structure matches a bulk phishing/spam tracking kit — likely recon to confirm the mailbox is active.

## What the email looks like

Subject: `Votre colis est bloqué au centre` — French for "Your package is blocked at the center." The display name is `Chronopost 📦`.

The HTML body is styled as a "LOGISTICS EXPRESS GLOBAL TRACKING SYSTEM" alert. It shows a fake tracking reference `#FR-9822-TK`, greets the recipient as `phishing@pot`, and claims an address error or unpaid €0.99 customs fee blocks delivery. The urgency line says "Expire dans 14 heures" (expires in 14 hours). The main button pushes a click-through. The footer has an unsubscribe-style link.

There's a tracking pixel at `http://kyempapu.org/track/?act=op&...` that fires when the email is opened. The plain-text part is minimal — only HTML is present.

## Who sent it?

The display name says Chronopost, but the real `From` address is `no-reply@odzahquwvpiypw` — a malformed address with no TLD. The envelope sender (in `Sender` header) is `CNPG496KBEXEY9TS4LF28AAI@SNDQJO8F3TKXD4.com`, a randomly generated domain. `Reply-To` is `reply-CNPG496KBEXEY9TS4LF28AAI@in2.getdrip.com`, a legitimate Drip marketing platform subdomain abused for reply routing. None of these tie to the real Chronopost.

On authentication checks:
- **SPF:** `none` (sender IP is 20.24.45.102, HELO `momf.fioridigusto.it` does not designate permitted sender hosts)
- **DKIM:** `none` (message not signed)
- **DMARC:** `none` action=none (no DMARC policy, alignment fails because From domain has no TLD)

Microsoft's spam filter gave the email **SCL 9/9** (maximum spam confidence). The `X-Microsoft-Antispam-Mailbox-Delivery` header shows it was delivered to Junk.

## Where did it come from?

The sending IP is `20.24.45.102`, with HELO `momf.fioridigusto.it`. This IP resolves to Microsoft Corporation infrastructure (Azure-adjacent). Both VirusTotal and AbuseIPDB show no prior reports for this IP — likely a one-time or low-use sender riding on legitimate cloud infrastructure.

The HELO domain `momf.fioridigusto.it` appears to be a compromised or disposable host. The envelope sender domain `SNDQJO8F3TKXD4.com` and From local-part `odzahquwvpiypw` are algorithmically generated strings with no reputation history.

The `Reply-To` domain `in2.getdrip.com` belongs to Drip (a legitimate email marketing platform by ActiveCampaign), suggesting the actor abused a trial or compromised account for reply handling.

## What do the links do?

The email contains three tracked links sharing identical campaign parameters (`pid=1338_rd`, `uid=20`, `cmpid=0`, `ofid=5114`, `lid=466`, `cid=6983baaef125cc1528f7e2f6`):

1. **Open tracking (pixel):** `http://kyempapu.org/track/?act=op&...` — fires on email open
2. **Click-through (main button & header/logo):** `http://kyempapu.org/?act=cl&...` — the primary redirect
3. **Unsubscribe:** `http://kyempapu.org/?act=un&...` — standard unsubscribe-style link

This parameter structure indicates a **templated bulk phishing/spam tracking kit**, not a one-off page.

On VirusTotal, the click-through URL `kyempapu.org/?act=cl&...` is flagged by G-Data and BitDefender as phishing; 3 other vendors flag as spam/suspicious. urlscan.io shows the site hosted in a bulk kit infrastructure.

No attachments. No credential-harvesting form in the email.

## What I didn't do

I didn't open the link in a browser, detonate it in a sandbox, or follow the redirect chain beyond the initial URL. I only checked reputation on VirusTotal and urlscan. The verdict is based on email content, header analysis, and link reputation — not on landing page behavior.

## Conclusion

True positive, low severity. The email impersonates Chronopost with a fake delivery notification, uses a €0.99 fee and 14-hour countdown to pressure a click, and the link structure matches a bulk phishing/spam tracking kit. All authentication fails (SPF/DKIM/DMARC `none`), Microsoft already scored it SCL 9, and no credential form or malicious attachment is present. The tracking pixel and click links likely serve as recon to confirm the mailbox is active.

**Actions:** Block sender IP `20.24.45.102`, block domains `SNDQJO8F3TKXD4.com`, `kyempapu.org`, and `odzahquwvpiypw` (From local-part). Inform SOC and IT teams. No escalation needed.

## IOCs (clues you can search for or block)

| Type | Value | Note |
|---|---|---|
| Sender IP | `20.24.45.102` | Microsoft Corp infrastructure; HELO `momf.fioridigusto.it`; no VT/AbuseIPDB hits |
| From address | `no-reply@odzahquwvpiypw` | Malformed, no TLD, algorithmically generated |
| Envelope sender domain | `SNDQJO8F3TKXD4.com` | Randomly generated, one-time use, no reputation |
| Reply-To domain | `in2.getdrip.com` | Legitimate Drip (ActiveCampaign) platform, abused for reply routing |
| HELO domain | `momf.fioridigusto.it` | Likely compromised/disposable host |
| URL (click) | `http://kyempapu.org/?act=cl&pid=1338_rd&uid=20&cmpid=0&ofid=5114&lid=466&cid=6983baaef125cc1528f7e2f6` | Flagged by G-Data, BitDefender as phishing; bulk tracking kit |
| URL (tracking pixel) | `http://kyempapu.org/track/?act=op&pid=1338_rd&uid=20&cmpid=0&ofid=5114&lid=466&cid=6983baaef125cc1528f7e2f6` | Open tracking, same kit |
| URL (unsubscribe) | `http://kyempapu.org/?act=un&pid=1338_rd&uid=20&cmpid=0&ofid=5114&lid=466&cid=6983baaef125cc1528f7e2f6` | Unsubscribe link, same kit |
| Domain | `kyempapu.org` | Campaign landing/tracking domain |
| Subject line | `Votre colis est bloqué au centre` | |
| Tracking reference | `#FR-9822-TK` | Fake tracking number in email body |
| Campaign ID | `6983baaef125cc1528f7e2f6` | Appears in all tracked links (cid parameter) |