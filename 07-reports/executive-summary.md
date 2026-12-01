# Executive Summary: Vulnerability Risk Review

**Organisation:** SafeTrust Cooperative Bank (fictional, lab environment)
**Date:** 30 November 2026 · **Prepared by:** Kafee Bin Mahbub
**Scope:** two simulated systems, the core banking database and an internal server

## Bottom line

Our scan found **299 security weaknesses**. Fixing them all at once is not realistic for a small IT team. Ranking them by technical severity alone would mark **59** as critical. Once we also weigh **how likely each one is to be attacked** and **how important the system is**, only **8 need action within 7 days**. We recommend starting there.

## Key numbers

| | |
|---|---|
| Weaknesses found | 299 (220 distinct vulnerability IDs) |
| Fix within **7 days** | 8 (5 distinct vulnerabilities) |
| Fix within **30 days** | 156 |
| Fix within **90 days** | 135 |
| Weaknesses with a vendor fix available | 266 of 299 (89%) |
| **After updating both systems to current versions** | **107 weaknesses (-64%); urgent items 8 down to 1** |

## What matters most

1. **Both systems run operating systems that no longer receive security updates** (Oracle Linux 7 and Debian 10). The scanner warned that its results may be incomplete for such systems, so the real exposure is probably higher than shown. This is the most important finding.
2. **Severity scores alone mislead.** Only 3 of the 59 "critical by score" items are urgent once attack likelihood and system value are included, and 5 of the 8 urgent items would be missed by a "fix scores of 9 and above" rule.
3. **Two urgent findings (the same weakness in two components) have no vendor fix.** They need workarounds: limit who can reach the service, add monitoring, and plan to replace the system.
4. **Most of the problem is fixable by updating.** Rebuilding both systems on supported, current versions would remove the large majority of findings.

## What updating achieves (rescan results)

We rescanned after replacing both systems with current versions:

- **Findings fell from 299 to 107 (-64%)** and the urgent items from 8 to 1. Total risk (the sum of all priority scores) fell by 67%.
- **Core banking database:** no weaknesses remain in the operating system itself. The 35 that remain sit in two bundled parts: a small helper program (26) and Python libraries inside the MySQL Shell tool (9). Fixes exist for all of them, but they need a rebuilt image.
- **Internal server:** 72 remain, none urgent. **71 have no vendor fix yet**, so they need workarounds and monitoring, not patching.
- This was a move to newer major versions, which would need testing in a real bank before go-live.

## Recommended actions

| # | Action | Owner | When |
|---|---|---|---|
| 1 | Fix the 8 urgent findings; apply workarounds where no fix exists | IT operations | 7 days |
| 2 | Plan migration of both systems to supported operating systems and versions | CISO / IT head | 30 days to plan |
| 3 | Fix the remaining findings in the 30-day band | IT operations | 30 days |
| 4 | Adopt the remediation SLA policy (7 / 30 / 90 days) | Management | Next review |
| 5 | Rescan after fixes and report the reduction in critical vulnerabilities | CISO | After each fix cycle |

## Regulatory fit

The findings are mapped to Bangladesh Bank's **Cybersecurity Framework v1.0 (March 2026)** and **ICT Security Guideline v4.0 (2023)**. Notable points: the Framework asks for critical patches within one month (clause 4.1.4.12), and the Guideline says end-of-life libraries should not be used (clause 6.1.7) and that the asset inventory should record end-of-support dates (clause 5.1.2.2). Press coverage (The Business Standard, 29 March 2026) reports that the Framework must be fully implemented by 31 December 2026.

## Limits of this review

This is a laboratory test on two systems, not an audit of a real institution. The scoring weights are a reasoned starting point and have not yet been tested at a real bank. Web application testing is still to be added.

---

### সারসংক্ষেপ (বাংলা)

এই প্রকল্পে একটি কাল্পনিক ছোট ব্যাংকের দুটি সিস্টেম পরীক্ষাগারে স্ক্যান করা হয়েছে এবং মোট ২৯৯টি নিরাপত্তা দুর্বলতা পাওয়া গেছে। শুধু CVSS স্কোর দেখলে ৫৯টি দুর্বলতা "ক্রিটিক্যাল" মনে হয়। কিন্তু আক্রমণের সম্ভাবনা (EPSS) এবং সিস্টেমের গুরুত্ব বিবেচনা করলে মাত্র ৮টি দুর্বলতা ৭ দিনের মধ্যে ঠিক করা জরুরি। দুটি সিস্টেমই এমন অপারেটিং সিস্টেমে চলছে যার নিরাপত্তা আপডেট আর পাওয়া যায় না, তাই সেগুলো পরিবর্তন করা সবচেয়ে গুরুত্বপূর্ণ পদক্ষেপ। ফলাফল বাংলাদেশ ব্যাংকের সাইবার সিকিউরিটি ফ্রেমওয়ার্ক (২০২৬) ও আইসিটি সিকিউরিটি গাইডলাইন (৪.০) অনুযায়ী মেলানো হয়েছে। সিস্টেম দুটি আধুনিক সংস্করণে আপডেট করে আবার স্ক্যান করলে দুর্বলতা ২৯৯ থেকে ১০৭-এ নামে এবং জরুরি দুর্বলতা ৮ থেকে ১-এ কমে। তবে যে দুর্বলতাগুলোর জন্য এখনো কোনো প্যাচ নেই সেগুলোর জন্য বিকল্প নিরাপত্তা ব্যবস্থা ও নজরদারি দরকার। এটি শুধু পরীক্ষাগারে যাচাই করা হয়েছে, কোনো বাস্তব প্রতিষ্ঠানে নয়।
