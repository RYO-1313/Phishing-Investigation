# Fake ISP Fiber Advertisement

**Verdict:** True Positive — Low Risk (Recon)
**Sample:** [sample-8609.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8609.eml)
**Email date:** 18 Apr 2026 · **Analyzed:** 26 Jul 2026 · **Analyst:** Youssef Touhami

> This is a practice investigation on a captured sample, not an incident from a live environment.

## The short version

An email posing as an ISP offering cheaper fiber pricing turned out to be phishing spam with a tracking link, no credential harvesting or malicious payload. The email fails all authentication (SPF/DKIM/DMARC `none`), the sender domain is a random string, and the single tracking link is flagged as suspicious. This appears to be a reconnaissance attempt to validate the target's email as active.

## What the email looks like

Subject: `Votre adresse est éligible : -300€/an sur la fibre ? 🌐` — French for "Your address is eligible: -300€/year on fiber?" The display name and From address are algorithmically generated: `SNLCTC48@F15OHZNAWS03XM546WOITWUPXS0D.com`.

The body claims the recipient's address is eligible for a fiber discount. There's a single tracked HTML link — no redirect chain to a credential form, no attachment. The plain-text part is minimal.

## Who sent it?

The `From` address is `SNLCTC48@F15OHZNAWS03XM546WOITWUPXS0D.com` — a randomly generated domain with no valid TLD structure. `Reply-To` is `areply-[nu_24]@in2.getdrip.com`, a legitimate Drip marketing platform subdomain abused for reply routing.

On authentication checks:
- **SPF:** `none`
- **DKIM:** `none`
- **DMARC:** `none`

No authentication passes at all. The received chain shows no obvious spoofing signs beyond the randomly generated sender domain.

## Where did it come from?

The sending IP is `108.143.19.9`, which resolves to Microsoft Corporation infrastructure (cloud-hosted). This suggests the sender used Azure-adjacent infrastructure rather than a dedicated malicious host — common for bulk spam/marketing campaigns. VirusTotal and AbuseIPDB show no prior reports on this IP.

The sender domain `F15OHZNAWS03XM546WOITWUPXS0D.com` is not found in VirusTotal or AbuseIPDB — the random letters are a clear red flag for a disposable, one-time-use domain.

## What do the links do?

The email contains one tracked link:

- **Tracking pixel / click:** `https://kyempapu.org/track/?act=op&pid=1330_rd&uid=20&cmpid=0&ofid=4865&lid=466&cid=6983baaef125cc1528f7e2f6`

The redirect chain led to a final landing page. The behavior was tracking only — no credential form, no malicious payload. The URL is flagged by Gridinsoft as suspicious.

The campaign parameters (`pid=1330_rd`, `uid=20`, `cid=6983baaef125cc1528f7e2f6`) match the same tracking kit structure seen in other bulk phishing/spam campaigns (notably the same `cid` value `6983baaef125cc1528f7e2f6` appears in the Chronopost cases).

No attachments. No credential-harvesting form in the email.

## What I didn't do

I didn't open the link in a browser, detonate it in a sandbox, or fully trace the redirect chain. I only checked reputation on VirusTotal and the URL scanner. The verdict is based on email content, header analysis, and link reputation — not on landing page behavior.

## Conclusion

True positive, low severity. The email impersonates an ISP with a fake fiber offer, uses a tracking link flagged as suspicious, and all authentication fails. No credential-harvesting form or malicious payload present. The embedded tracking link likely serves as recon to confirm the target mailbox is active. The shared campaign ID (`cid=6983baaef125cc1528f7e2f6`) with the Chronopost cases suggests the same bulk phishing/spam kit operator.

**Actions:** Block sender IP `108.143.19.9`, block domain `F15OHZNAWS03XM546WOITWUPXS0D.com` and tracking domain `kyempapu.org`. Inform SOC and IT teams. No escalation needed.

## IOCs (clues you can search for or block)

| Type | Value | Note |
|---|---|---|
| Sender IP | `108.143.19.9` | Resolves to Microsoft Corporation; no VT/AbuseIPDB hits |
| From domain | `F15OHZNAWS03XM546WOITWUPXS0D.com` | Randomly generated, not in VT/AbuseIPDB |
| Reply-To domain | `in2.getdrip.com` | Legitimate Drip marketing platform, abused for reply routing |
| URL | `https://kyempapu.org/track/?act=op&pid=1330_rd&uid=20&cmpid=0&ofid=4865&lid=466&cid=6983baaef125cc1528f7e2f6` | Flagged by Gridinsoft as suspicious; same tracking kit as Chronopost cases |
| Domain | `kyempapu.org` | Campaign landing/tracking domain |
| Subject line | `Votre adresse est éligible : -300€/an sur la fibre ? 🌐` | |
| Campaign ID | `6983baaef125cc1528f7e2f6` | Shared with Chronopost bulk kit campaigns |