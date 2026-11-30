# Fake Product Report Email (The Lions Spray)

**Verdict:** True Positive, Severity 4
**Sample:** [sample-10897.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10897.eml)
**Email date:** 21 Jun 2026 · **Analyzed:** 15 Nov 2026 · **Analyst:** Youssef Touhami

> This is a practice investigation on a captured sample, not an incident from a live environment.

## The short version

A user (carl) reported an email from "The Lions Spray Verbraucherreport" with the German subject "The Lions Spray analysiert den Erfolg des Produkts" (The Lions Spray analyzes the product's success). The body is a single image — clicking it redirects. The email was relayed through Gmail and fails authentication (SPF fail, DKIM fail, DMARC none, compauth fail). VirusTotal flags the link with 11 vendors (phishing to malicious). When clicked, the link lands on a "buy this domain" page.

## What the email looks like

Subject: `The Lions Spray analysiert den Erfolg des Produkts` — German for "The Lions Spray analyzes the product's success." The display name is `The Lions Spray Verbraucherreport`.

The body is a single image — no text content, just one large clickable image. Clicking anywhere on the image redirects to the malicious link. The plain-text part contains only a large block of random characters (likely padding/obfuscation).

## Who sent it?

The `From` address is `rain.baker@vfggamerisons999.onmicrosoft.com` — an `onmicrosoft.com` subdomain. The `Return-Path` is the same. The display name impersonates "The Lions Spray Verbraucherreport" (a German consumer report style brand).

On authentication checks:
- **SPF:** `fail` (sender IP 209.85.128.193 is not authorized for `vfggamerisons999.onmicrosoft.com`)
- **DKIM:** `fail` (signature did not verify; signing domain is `send.workwithshadow.com`, not the From domain)
- **DMARC:** `none` action=none (no DMARC policy published)
- **CompAuth:** `fail` (Microsoft's composite authentication)

The only green result is SPF domain alignment: the From and Return-Path domains match (`vfggamerisons999.onmicrosoft.com`).

Microsoft's own headers: `X-SID-Result: FAIL`, SCL 5 (medium spam confidence), BCL 0.

The Message-ID (`...@mail.gmail.com`) is a Gmail-generated ID, so the email wasn't sent directly from the sender's domain — it was re-sent through Gmail. The Received chain confirms this:
1. `mail-yw1-f193.google.com` (209.85.128.193) → `CH2PEPF0000009D.mail.protection.outlook.com`
2. → `CH0PR08CA0020.namprd08.prod.outlook.com`
3. → `SN7PR10MB7104.namprd10.prod.outlook.com`
4. → `MW4PR10MB5749.namprd10.prod.outlook.com` (final delivery)

The email also shows Klaviyo headers (`X-Kmail-*`, `Feedback-ID`), suggesting it was sent via the Klaviyo email marketing platform, then relayed through Gmail API (`gmailapi.google.com` with HTTPREST).

## Where did it come from?

The sending IP is `209.85.128.193` (`mail-yw1-f193.google.com`), which belongs to Google LLC (AS15169), Data Center/Web Hosting/Transit, Atlanta, Georgia, US.

- **VirusTotal:** clean
- **AbuseIPDB:** 0% (Low Risk). Community reports are mostly spam, 3 under Email Spam, latest 2026-11-18.

The IP itself is Google's infrastructure and comes back clean — the abuse is happening at the application/account level (Klaviyo → Gmail API → Microsoft), not the infrastructure level.

The sender domain `vfggamerisons999.onmicrosoft.com` appears to be a throwaway Microsoft 365 tenant. The DKIM signing domain `send.workwithshadow.com` is unrelated to either the From domain or the impersonated brand.

## What do the links do?

The email has one click-through link (the entire image is a link):

- **Click-through (image):** `https://cricktoon.org/4HHYIe21654jocx1466dqlqhdcujw114YBDUUXFJCJJWGUF23463PHCS646923k1`

On VirusTotal, **11 vendors flag this URL**, with labels ranging from phishing to malicious.

I clicked it — the page just says "buy this domain". The URL scanner couldn't scan it.

No file attachments. The email body is a single image with the link embedded.

## What I didn't do

I didn't detonate the link in a sandbox or trace the redirect chain beyond the initial click. The verdict is based on email content, header analysis, and link reputation — not on extended landing page behavior.

## Conclusion

True Positive, Severity 4. The email fails SPF, DKIM, DMARC and compauth, with only SPF domain alignment passing. It was relayed through Gmail (via Klaviyo/Gmail API), and the sender IP is Google's (clean on VirusTotal, 0% on AbuseIPDB). The link is flagged by 11 VirusTotal vendors, and clicking it lands on a "buy this domain" page — likely an expired/parked domain repurposed for phishing, or a placeholder.

**Actions taken:** Sender blocked, URL blocked, user contacted, team informed.

## IOCs (clues you can search for or block)

| Type | Value | Note |
|---|---|---|
| Sender IP | `209.85.128.193` | Google LLC (AS15169), mail-yw1-f193.google.com; clean on VT, 0% on AbuseIPDB |
| Domain (From / Return-Path) | `vfggamerisons999.onmicrosoft.com` | Throwaway M365 tenant; SPF alignment passes, SPF/DKIM/compauth fail |
| Email address | `rain.baker@vfggamerisons999.onmicrosoft.com` | From and Return-Path; display name "The Lions Spray Verbraucherreport" |
| DKIM signing domain | `send.workwithshadow.com` | Unrelated to From domain or impersonated brand |
| Domain | `cricktoon.org` | Click-through link domain; lands on "buy this domain" page |
| URL | `https://cricktoon.org/4HHYIe21654jocx1466dqlqhdcujw114YBDUUXFJCJJWGUF23463PHCS646923k1` | Image link in body; 11 VT vendors flag as phishing/malicious |
| Subject line | `The Lions Spray analysiert den Erfolg des Produkts` | German: "The Lions Spray analyzes the product's success" |
| MITRE ATT&CK | T1566.002 — Phishing: Spearphishing Link | |