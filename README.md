# Phishing Investigations

Practice investigations on public phishing samples. Each case links to the full write-up.

| Case | Summary | Date | Sample | Verdict |
|---|---|---|---|---|
| [DETRAN Toll Phishing](./phishing-case-detran-toll) | Fake unpaid toll notice impersonating DETRAN, Brazil's traffic authority, with a payment link built to steal card details. | 2026-06-09 | [sample-8550.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8550.eml) | True Positive — Escalated to L2 SOC |
| [Fake Fiber advertisement](./Fake-better-fiber-spam) | Fake ISP fiber ad with a tracking link; no credential form or malicious payload. | 2026-07-26 | [sample-8609.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8609.eml) | True Positive — Low Risk (Recon) |
| [Fake Delivery Notification](./Fake-Delivery-Notification) | Fake Chronopost delivery notice with a small customs fee; auth fails and the links match a bulk phishing/spam kit. | 2026-08-11 | [sample-8600.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8600.eml) | True Positive — Low Risk (Recon / Bulk Spam) |
| [Fake Product Report Email](./Fake%20Product%20Report%20Email) | German email impersonating The Lions Spray, one image link; auth fails and 11 vendors flag the URL. | 2026-11-15 | [sample-10897.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10897.eml) | True Positive — Severity 4 |
| [Fake ExtremeSpins casino bonus](./Fake-ExtremeSpins-casino-bonus) | Fake ExtremeSpins VIP casino bonus (€1,000 + 100 free spins) sent from a Firebase subdomain; main link flagged by 10 vendors. | 2026-11-26 | [sample-8888.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-8888.eml) | True Positive — Low Severity |
| [Fake Chronopost Delivery #2](./Fake-Chronopost-Delivery-2) | Fake Chronopost parcel notice with €0.99 fee and 14-hour countdown; all auth fails, links go to a bulk tracking kit flagged by 5 vendors. | 2026-11-28 | [sample-9999.eml](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-9999.eml) | True Positive — Low Severity |

Dates are the collection/analysis dates recorded in each case folder.
