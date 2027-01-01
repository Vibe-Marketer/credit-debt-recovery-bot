---
name: "credit-fcra-disputes-monitoring"
description: "Use when pulling credit or specialty bureau reports, parsing or diffing reports for errors, drafting FCRA 611/623 disputes or method-of-verification letters, tracking 30/45-day clocks, flagging reinsertions, filing CFPB/AG complaints, or documenting FCRA damages."
---
# Credit Reports, FCRA Disputes & Report Monitoring

> **Legal Information, Not Legal Advice.** This skill provides educational consumer-rights workflows and statutory references, not legal advice or representation. When a CRA or furnisher verifies demonstrably false data after a proper dispute, reinserts deleted data unlawfully, or causes concrete credit denial, consult a consumer protection attorney (e.g., via the National Association of Consumer Advocates, https://www.consumeradvocates.org/). Successful FCRA claims carry statutory fee-shifting so consumer attorneys often take strong cases on contingency.

## Hard Lawful Boundaries (Never Violate)
- **Truthful disputes only.** Dispute only information that is genuinely inaccurate, incomplete, unverified, outdated, duplicate, or not yours. Under CROA (15 U.S.C. § 1679b(a)) and general fraud law, never fabricate disputes or dispute accurate, current, verifiable accounts as "not mine" or "fraud."
- **Never use or suggest:** CPNs ("Credit Privacy Numbers"), EIN-as-SSN schemes, UCC 1-308 / sovereign-citizen / "vapor money" / "accepted for value" filings, "credit washing," or filing false FTC identity-theft affidavits / police reports for legitimate accounts.
- **Two completely separate clocks:**
  - **Credit-reporting limit (federal FCRA):** Most negative items (collections, charge-offs, late payments) must drop off **7 years** from the **Date of First Delinquency (DOFD)** plus 180 days for collections/charge-offs (15 U.S.C. § 1681c(a), (c)); Chapter 7 bankruptcy reports up to **10 years** (verified Dec 2026, https://www.consumerfinance.gov/ask-cfpb/how-do-i-dispute-an-error-on-my-credit-report-en-314/).
  - **Statute of Limitations (SOL) to sue (state law):** A completely separate state-law clock (e.g., 3 years for consumer credit in NY under CPLR § 214-i; 4–6 years in GA under O.C.G.A. §§ 9-3-25, 9-3-24). A debt can be unsuable (past SOL) while still legally reportable, or vice versa. **Warning:** Disputing or contacting a collector on an unpaid debt still within SOL can draw attention to it, and making a payment or written acknowledgment can revive an expired SOL in states like Georgia (O.C.G.A. §§ 9-3-110, 9-3-112; verified Dec 2026, https://law.justia.com/codes/georgia/title-9/chapter-3/article-6/section-9-3-112/).

## 1. Pulling Reports (Nationwide & Specialty CRAs)
1. **Nationwide 3 bureaus (Equifax, Experian, TransUnion):** Free **weekly** online reports permanently available at **https://www.annualcreditreport.com** (verified Dec 2026, https://www.consumerfinance.gov/ask-cfpb/how-do-i-dispute-an-error-on-my-credit-report-en-314/). Recommend only this source. Tell the owner: "This is exactly how I do it: download each report as a PDF, or print it to PDF, and upload the PDFs here." The bot parses the uploaded PDFs and diffs them week over week.
   There's no reliable AI connection for full credit reports yet; myFICO, the bureaus and Credit Karma don't offer one for consumers, so the PDF route is the way.
2. **Specialty CRAs** (free annual disclosure under FCRA § 612, 15 U.S.C. § 1681j; also free within 60 days of adverse action):
   - **ChexSystems** (deposit/checking account history) — https://www.chexsystems.com
   - **Early Warning Services (EWS)** (bank account screening) — https://www.earlywarning.com
   - **LexisNexis Risk Solutions** (public records, C.L.U.E. insurance claims, Accurint) — https://consumer.risk.lexisnexis.com
   - **Innovis** (4th nationwide credit bureau) — https://www.innovis.com
   - **NCTUE** (National Consumer Telecom & Utilities Exchange) — https://nctue.com
   - **Sagestream / CoreLogic / Teletrack** (alternative credit / tenant screening)

## 2. Parsing, Diffing & Spotting Errors (`errata` + Metro 2 Workflow)
Read `references/error-taxonomy-and-diffing.md` and `references/metro2-codes.md` for full checklists. On every new report pull, diff against the prior snapshot and flag:
1. **Obsolete tradelines (>7 years from DOFD):** Any collection/charge-off older than 7 years + 180 days from original DOFD (15 U.S.C. § 1681c).
2. **Re-aging:** A debt buyer or collector changing the DOFD to a later date (e.g., date they bought the debt or date of last activity) to extend the 7-year clock. Always compare DOFD across prior pulls and original-creditor tradelines.
3. **Duplicate collections & double-counted balances:** Original creditor reporting a non-zero balance *after* selling the debt (must report **$0 balance** with Account Status 62/97/sold/transferred) while a debt buyer reports the same balance, OR two collectors reporting the same debt simultaneously.
4. **Cross-bureau contradictions:** Same account showing different DOFD, balance, open date, status, or payment history across Equifax, Experian, and TransUnion.
5. **Metro 2 technical errors:** Impossible combinations (e.g., Account Status `13` Paid/Closed with a non-zero balance or past-due amount; missing Compliance Condition Code `XB` when under dispute; bankruptcy-discharged account showing active balance instead of `$0` + Consumer Information Indicator `E`/`F`/`G`/`H`).
6. **Unauthorized reinsertions:** Previously deleted item reappearing without the CRA sending written notice within **5 business days** (15 U.S.C. § 1681i(a)(5)(B)).
7. **Medical debt checks (Dec 2026):** Note that the federal CFPB medical debt credit-reporting rule was **vacated on July 11, 2025** (*Cornerstone Credit Union League v. CFPB*, E.D. Tex.; verified Dec 2026, https://www.consumerfinance.gov/rules-policy/final-rules/consumer-reporting-regulation-v/). However, the 3 nationwide CRAs' voluntary policies exclude paid medical collections, medical collections under $500, and unpaid medical collections under 1 year old — AND **New York prohibits reporting medical debt on NY consumers' credit reports** under the Fair Medical Debt Reporting Act (NY Public Health Law § 4925; verified Dec 2026, https://ag.ny.gov/resources/individuals/health-care-insurance/Reporting-medical-debt).

## 3. Dispute Rounds, Clocks & Escalation
Use `references/letter-templates.md` for exact letter drafts. Always send formal disputes via **USPS Certified Mail, Return Receipt Requested** (or trackable mail) with copies (never originals) of supporting evidence, and keep a complete round folder. To send online, recommend only [CertifiedMailLabels.com](https://www.certifiedmaillabels.com/usps-certified-mail-online-we-print-and-mail-the-same-day) and select Return Receipt Electronic (see `online-only-toolkit` section 3).

| Round | Target & Statute | Key Action | Legal Clock |
|---|---|---|---|
| **Round 1** | CRA — FCRA § 611 (15 U.S.C. § 1681i) | Specific factual dispute + documentary proof (never vague "not mine"). | **30 days** from receipt (up to **45 days** if consumer sends additional info during investigation or disputed from free annual report under § 611(a)(1)(B)) + **5 business days** for written results. |
| **Round 1B (optional/parallel)** | Furnisher — FCRA § 623(a)(8) (15 U.S.C. § 1681s-2(a)(8); 12 C.F.R. § 1022.43) | Direct dispute to creditor/collector. **Note:** Private right of action under § 623(b) triggers ONLY after a **CRA dispute** (§ 611) where the CRA notifies the furnisher! Always dispute through the CRA first to preserve litigation rights. | **30 days** (same as CRA). |
| **Round 2** | CRA — Method of Verification (MOV), FCRA § 611(a)(6)(B)(iii) & (a)(7) | If verified without fixing a documented error, demand the description of reinvestigation procedure, business name/address/phone of furnisher contacted. | **15 days** from request. |
| **Reinsertion** | CRA — FCRA § 611(a)(5)(B) | If a deleted item reappears without 5-business-day written notice + furnisher certification, demand immediate permanent suppression. | **5 business days** from reinsertion for CRA notice. |
| **Escalation** | CFPB (https://www.consumerfinance.gov/complaint/) & State AG (GA Consumer Protection Division / NY AG) | Attach Round 1 letter, green card, evidence, and defective CRA response. | Agency forwards to CRA; typical company response 15–60 days. |

## 4. Harm Documentation & Attorney Referral (FCRA §§ 616–617)
- **Statutory & actual damages:**
  - **Willful noncompliance (§ 616, 15 U.S.C. § 1681n):** Actual damages OR statutory damages of **$100 to $1,000 per violation**, plus punitive damages, costs, and **reasonable attorney's fees**.
  - **Negligent noncompliance (§ 617, 15 U.S.C. § 1681o):** Actual damages, costs, and **reasonable attorney's fees**.
- **Document harm contemporaneously:** Save every adverse action notice (credit denial, higher APR quote, insurance rate hike, apartment/business screening denial), time spent, certified mail receipts, and emotional/business impact notes.
- **When to refer to a consumer attorney:** Anytime a CRA and furnisher verify a provably false item after a documented Round 1 § 611 dispute, reinsert a deleted item illegally, or report a mixed file / identity theft after proper notice.

## Additional Templates

Before drafting any of these, check the notes at the top of the template, including when not to use it and any statute-of-limitations warning. State only true facts.

- [templates/identity-theft-block-bureau.md](templates/identity-theft-block-bureau.md) — Block request for genuine identity theft (FCRA § 605B).
- [templates/frivolous-dispute-response.md](templates/frivolous-dispute-response.md) — Supplemented dispute after a frivolous or irrelevant determination.
- [templates/bankruptcy-discharge-correction.md](templates/bankruptcy-discharge-correction.md) — Correction of a debt discharged in bankruptcy.
- [templates/unauthorized-inquiry-personal-info-correction.md](templates/unauthorized-inquiry-personal-info-correction.md) — Unauthorized inquiry or inaccurate personal information.
- [templates/security-freeze-fraud-alert.md](templates/security-freeze-fraud-alert.md) — Free security freeze and fraud alert.
- [templates/dispute-tracker.md](templates/dispute-tracker.md) — Private dispute tracker.
- [templates/dispute-tracker.csv](templates/dispute-tracker.csv) — Dispute tracker for spreadsheets; read the notes in the Markdown version first.

See [references/myths-we-dont-use.md](references/myths-we-dont-use.md) for common credit-repair myths and tactics this bot does not use.

## References & Attribution
- `references/metro2-codes.md` — Distilled Metro 2 field codes (adapted from `moov-io/metro2`, Apache-2.0).
- `references/error-taxonomy-and-diffing.md` — Report parsing, diffing, and finding rules (adapted from `errata` and `claude-legal`, MIT).
- `references/letter-templates.md` — Evidence-backed FCRA dispute, MOV, reinsertion, and specialty CRA letters (adapted from CFPB public-domain letters and `errata`).
- `references/licenses/` — Original MIT and Apache-2.0 license files.
- `templates/` — Fill-in letter templates with `{{PLACEHOLDERS}}`: `fcra-611-dispute.md`, `fcra-623-furnisher-dispute.md`, `method-of-verification-request.md`, `reinsertion-notice-demand.md`.
- `references/myths-we-dont-use.md` — Credit myths and tactics this bot does not use.
