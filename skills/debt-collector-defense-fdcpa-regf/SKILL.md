---
name: "debt-collector-defense-fdcpa-regf"
description: "Use when contacted by a third-party debt collector or debt buyer, reviewing a validation notice under Reg F 1006.34, drafting 30-day debt validation or cease-communication/writing-only letters, checking 7-in-7 call limits or time-barred debt rules, logging FDCPA/Reg F violations, or preparing an attorney referral."
---
# Debt Collector Defense (FDCPA & Regulation F)

> **Legal Information, Not Legal Advice.** This skill provides federal statutory and regulatory information (15 U.S.C. § 1692 et seq.; 12 C.F.R. Part 1006), not legal advice. Never ignore a court summons (switch to `consumer-debt-lawsuit-defense-ga-ny` immediately if sued).

## Hard Lawful Boundaries & SOL Warnings
- **Scope of FDCPA / Reg F:** Applies to **third-party debt collectors** and most **debt buyers** collecting **consumer** (personal/family/household) debts (15 U.S.C. § 1692a(5)–(6)). Generally does **not** cover original creditors collecting in their own name, nor commercial/business debts (such as an LLC business obligation) unless state law or a third-party misrepresentation applies.
- **Never acknowledge a debt or promise payment before checking SOL:**
  - **Georgia:** A written new promise or payment with written acknowledgment can **revive** a time-barred debt (O.C.G.A. §§ 9-3-110, 9-3-112; verified Dec 2026, https://law.justia.com/codes/georgia/title-9/chapter-3/article-6/section-9-3-112/).
  - **New York:** For consumer credit transactions, once the 3-year SOL expires, subsequent payment or written/oral affirmation **does not revive** the SOL (CPLR § 214-i; verified Dec 2026, https://www.nysenate.gov/legislation/laws/CVP/214-I). However, for non-consumer-credit contracts, a signed writing can still revive SOL under NY General Obligations Law § 17-101 (verified Dec 2026, https://www.nysenate.gov/legislation/laws/GOB/17-101).
- **Separate clocks:** Expiration of the state SOL does not automatically erase a tradeline before the FCRA 7-year reporting limit, and vice versa.
- **No pseudo-legal tactics:** Never send UCC 1-308, "debt validation by affidavit of truth," "wet-ink contract" sovereign-citizen scripts, or false fraud claims.

## 1. Validation Notice & the 30-Day Window (15 U.S.C. § 1692g; 12 C.F.R. § 1006.34)
- Within **5 days** of initial communication (unless included in the first contact), a debt collector must send a written **validation notice** containing the itemization date, itemized balance (principal, interest, fees, credits), current creditor, original creditor (if applicable), account number, and clear instructions to dispute within **30 days** (12 C.F.R. § 1006.34; verified Dec 2026, https://www.consumerfinance.gov/ask-cfpb/what-should-i-do-when-a-debt-collector-contacts-me-en-1695/).
- **Before furnishing to a credit bureau (12 C.F.R. § 1006.30(a)):** A collector generally cannot report a debt to a CRA until it first speaks with you or sends a validation notice and waits a reasonable period (at least 14 consecutive days for mailed notices).
- **Your 30-day power move:** Send a written **Dispute & Validation Request** (see `references/letter-templates.md`) via Certified Mail within 30 days of receiving the validation notice.
  - **Legal effect:** The collector **must cease all collection** of the disputed debt until it mails you verification of the debt (and the name/address of the original creditor if requested) (15 U.S.C. § 1692g(b)).
  - **Note:** Even *after* 30 days, you can still dispute the debt and demand they report it as disputed (`XB`), though the automatic statutory collection pause only applies inside the 30-day window.

## 2. Controlling Contact: Writing-Only vs. Full Cease-Communication
- **Limit to writing only (15 U.S.C. § 1692c(a)(1); 12 C.F.R. § 1006.14(h)):** Tell the collector in writing that phone calls, texts, and workplace contact are inconvenient and all future communication must be in writing to your mailing address. Keeps visibility into what they are doing without enduring calls.
- **Full Cease-Communication (15 U.S.C. § 1692c(c)):** A written notice stating you refuse to pay or want them to cease all communication bars further contact *except* to advise that collection is stopping or that they may/will invoke a specific remedy (such as filing a lawsuit).
  - **Strategic caution:** On a large, *unexpired* (in-SOL) debt, a full cease letter can push a collector straight to litigation. On a *time-barred* (out-of-SOL) debt, a cease or writing-only letter is usually very effective.
- **Electronic communication opt-out (12 C.F.R. § 1006.6(e)):** Every collector email or text must include a clear, conspicuous, reasonable opt-out method (e.g., replying "STOP").

## 3. Core Prohibitions to Watch & Log
| Rule | Citation | What Counts as a Violation |
|---|---|---|
| **Inconvenient hours** | 15 U.S.C. § 1692c(a)(1); 12 C.F.R. § 1006.6(b)(1) | Calls/texts before **8:00 a.m.** or after **9:00 p.m.** in the **consumer's local time**. |
| **7-in-7 call frequency** | 12 C.F.R. § 1006.14(b)(2) (verified Dec 2026, https://www.ecfr.gov/current/title-12/chapter-X/part-1006/subpart-B/section-1006.14) | Calling more than **7 times within 7 consecutive days** about a particular debt, or calling again within **7 days after having a telephone conversation** about that debt. |
| **Time-barred debt suits/threats** | 12 C.F.R. § 1006.26(b) | **Suing or threatening to sue** on a debt the collector knows or should know is past the applicable statute of limitations (strict liability under Reg F). |
| **Workplace calls** | 15 U.S.C. § 1692c(a)(3) | Calling your workplace after you tell them your employer prohibits such calls. |
| **Third-party disclosure** | 15 U.S.C. § 1692c(b) | Discussing your debt with family, friends, coworkers, or leaving an identifying voicemail others hear (beyond a compliant "limited-content message" under 12 C.F.R. § 1006.2(j)). |
| **False/misleading claims** | 15 U.S.C. § 1692e | Threatening arrest, wage garnishment without a judgment, misrepresenting the amount owed, failing to report a disputed debt as disputed (§ 1692e(8)), or impersonating an attorney/government. |
| **Unfair practices** | 15 U.S.C. § 1692f | Adding unauthorized fees/interest, depositing a post-dated check early, or contacting via postcard. |

## 4. Logging Violations, Damages & Attorney Referral
- Log every contact immediately using `references/violation-log-schema.md` (exact timestamp with timezone, phone number/email, collector name, debt referenced, verbatim quote/screenshot/recording, and statute implicated).
- **FDCPA Damages (15 U.S.C. § 1692k):** Actual damages + **statutory damages up to $1,000 per action** + court costs and **reasonable attorney's fees** (1-year statute of limitations from the date of violation under § 1692k(d)!).
- **When to call a consumer attorney:** Any clear FDCPA violation (7-in-7 breach, post-cease contact, threat to sue on time-barred debt, false credit reporting after dispute, workplace or third-party disclosure). Do not wait past the 1-year FDCPA filing deadline.

## Additional Templates

Before drafting any of these, check the notes at the top of the template, including when not to use it and any statute-of-limitations warning. State only true facts.

- [templates/identity-theft-collector-or-furnisher.md](templates/identity-theft-collector-or-furnisher.md) — Notice to a collector or furnisher about genuine identity theft.
- [templates/medical-debt-validation-reporting.md](templates/medical-debt-validation-reporting.md) — Medical debt validation and credit-reporting letter.
- [templates/time-barred-debt-notice.md](templates/time-barred-debt-notice.md) — Notice that a debt is past the statute of limitations.

## References & Attribution
- `references/letter-templates.md` — Validation, writing-only, cease-communication, and time-barred debt templates (adapted from CFPB public-domain letters and `errata`).
- `references/violation-log-schema.md` — Structured FDCPA/Reg F violation log and attorney handoff packet.
- `references/licenses/` — Original MIT licenses (`claude-legal`, `errata`).
- `templates/` — Fill-in letter templates with `{{PLACEHOLDERS}}`: `debt-validation-request.md`, `cease-communication-writing-only.md`, `do-not-call-workplace.md`.

## Online tools
Give the owner exactly one recommendation per need, with no lists of alternatives or unvetted paid products. Follow `online-only-toolkit` under "One recommendation per need." For certified mail, use [CertifiedMailLabels.com](https://www.certifiedmaillabels.com/usps-certified-mail-online-we-print-and-mail-the-same-day) with Return Receipt Electronic. If a notary is actually required, use [Proof](https://www.notarize.com); New York court papers usually don't need a notary, so use a CPLR 2106 affirmation first.
