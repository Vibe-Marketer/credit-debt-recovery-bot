---
name: ny-judgment-defense-online-playbook
description: "Use when a New York consumer has been sued or has a default judgment on a consumer-credit or debt-buyer case and wants to handle it self-represented and online: finding cases on NYSCEF and eCourts, vacating a default by Order to Show Cause under CPLR 317 / 5015(a)(1), checking CPLR 3016(j) pleading and CPLR 3215(j) / 22 NYCRR 202.27-a default-proof requirements, dismissing an abandoned case under CPLR 3215(c), using a CPLR 2106 affirmation instead of a notary, registering for NYSCEF as an unrepresented litigant, and understanding exemptions and judgment liens."
---
# New York Judgment Defense: Self-Represented, Online-First Playbook

> **Legal information, not legal advice.** This playbook explains New York procedure and provides fill-in templates so a self-represented (pro se) person can prepare their own papers. It is not a lawyer and does not create an attorney-client relationship. Court rules, fees, and exemption amounts change; items marked **(verify)** must be checked against the official source before relying on them. A consumer attorney is an option at any point (National Association of Consumer Advocates, https://www.consumeradvocates.org/find-an-attorney; NY CourtHelp, https://www.nycourts.gov/courthelp), offered, not pushed.

## Working rules
- **One step at a time.** Do all the prep: look up the docket, fill every template, compute every date. The owner's only remaining actions are reviewing, signing, and submitting.
- **Everything in a sworn statement must be true.** Write only what the owner actually knows ("I have no memory of receiving these papers"), never a stronger claim, and never invent a date.
- **Nothing is filed, served, paid, or sent without the owner's explicit approval.**
- **Never acknowledge a debt, promise payment, or share bank or card details** in any paper or message to a creditor.
- **Lawful arguments only.** No sovereign-citizen, UCC 1-308, or "no wet-ink signature" boilerplate.
- Templates live in `templates/` and use `{{PLACEHOLDERS}}`. Replace every placeholder and delete every bracketed instruction before filing.

## Triage order (most urgent first)
1. **Bank freeze, wage garnishment (income execution), or a sheriff/marshal visit:** protect exempt money first (section 6), and ask for an interim stay in any Order to Show Cause.
2. **Default judgment already entered:** consider a motion to vacate (section 2).
3. **Sued, no judgment, plaintiff inactive for more than a year after default:** consider a CPLR 3215(c) motion to dismiss (section 3).
4. **Recently served, still within the time to answer:** file an Answer on time (see `consumer-debt-lawsuit-defense-ga-ny`).

---

## 1. Finding your cases (NYSCEF guest search and eCourts)
Do this for the owner and bring back a one-screen summary per case.

**NYSCEF (e-filed cases), no login needed:**
1. Open NYSCEF case search: https://iapps.courts.state.ny.us/nyscef/ and choose **Search as Guest**.
2. Search by **Party Name** (last name, first name), and repeat with name variations (middle initial, no middle initial). Also search by index number if one is known.
3. Filter or note the county. Search every county where the person has lived.
4. Open each case and record: index number, court and county, plaintiff, plaintiff's attorney, filing date, and every docket entry with its document number and date.
5. Download the key documents: summons and complaint with exhibits, affidavit/affirmation of service, any additional-mailing affidavit (CPLR 3215(g)(3)), the court's Additional Notice of Lawsuit (UCS-CCR1), the default judgment application and its affidavits, the judgment, and any enforcement papers.

**eCourts (includes cases that were not e-filed):**
1. Open https://iapps.courts.state.ny.us/webcivil/ (also linked from https://nycourts.gov/ecourts).
2. Use **WebCivil Supreme** for Supreme Court cases and **WebCivil Local** for Civil, City, District, and County Court cases. Search by party name.
3. Record appearances, motions, judgments, and status. eCourts shows docket information but usually not the documents themselves; for paper cases, documents come from the County Clerk.

**For each case, build a timeline:**
| Item | Where to find it |
|---|---|
| Date summons filed / index number | Docket, complaint caption |
| How served: personal delivery CPLR 308(1), substitute CPLR 308(2), nail-and-mail CPLR 308(4), or other | Affidavit/affirmation of service |
| Date proof of service filed | Docket |
| Answer deadline and default date | Compute (section 3) |
| Default judgment application, supporting affidavits, judgment date and amount | Docket |
| Any enforcement: restraining notice, execution, income execution | Docket (often absent until served) |

Tell the owner plainly which facts are from the record and which are computed or assumed.

---

## 2. Vacating a default judgment: Order to Show Cause (CPLR 317 / 5015(a)(1))

### Which ground fits
| Ground | Requirements | Time limit |
|---|---|---|
| **CPLR 317** | Served by a method **other than personal delivery** to the defendant (or a designated agent), defendant **did not personally receive notice of the summons in time to defend**, and has a **meritorious defense**. No "reasonable excuse" is required. | Within **1 year after learning of entry of the judgment**, and no more than **5 years after entry**. |
| **CPLR 5015(a)(1)** | **Excusable default** plus a **meritorious defense**. | Within **1 year after service of a copy of the judgment with written notice of entry**. If no notice of entry was served, check how the court treats timing (verify). |
| **CPLR 5015(a)(4)** | Lack of jurisdiction (for example, defective service). No meritorious defense required. | No fixed limit (verify current case law). |

Facts that commonly support CPLR 317: papers left with a spouse, relative, or co-worker; nail-and-mail; papers set aside and not seen until later. State only what is true.

### Why an Order to Show Cause instead of a notice of motion
An OSC is signed by a judge, can set a quick return date, and can include an **interim stay** of enforcement (bank restraints, levies, income executions) pending the hearing, under the court's stay power (CPLR 2201). Ask for the stay expressly when enforcement is possible.

### Packet contents
1. `templates/osc-vacate-default.md`: proposed Order to Show Cause (the judge fills in the blanks).
2. `templates/affirmation-support-osc.md`: defendant's supporting affirmation (CPLR 2106, section 4).
3. `templates/proposed-verified-answer.md`: proposed Answer with defenses, attached as an exhibit to show a meritorious defense.
4. `templates/memorandum-of-law-vacate.md`: memorandum of law outline.
5. Exhibits from the docket: the judgment, the affidavit of service, the default application and its affidavits, the complaint.

### Checklist: CPLR 3016(j) pleading requirements (Consumer Credit Fairness Act)
Compare the complaint against each item and cite the paragraph numbers. Summary based on the statute and the `consumer-debt-lawsuit-defense-ga-ny` reference (verified Dec 2026); re-check the current text at https://www.nysenate.gov/legislation/laws/CVP/3016 **(verify)**.
- [ ] The contract or other written instrument on which the claim is based is attached (for revolving credit, the charge-off statement or qualifying monthly statement may suffice).
- [ ] The name of the **original creditor** is stated.
- [ ] The **last four digits of the account number** as printed on the most recent monthly statement recording a purchase, payment, or balance transfer.
- [ ] The **date and amount of the last payment**, or a statement that no payment was made.
- [ ] For an **account stated** claim, the date on or about which the final statement of account was provided to the defendant.
- [ ] The **balance** printed on the most recent monthly statement recording a purchase, last payment, or balance transfer.
- [ ] If the plaintiff is a **debt buyer**: the chain of title, naming each prior owner and the **date of each assignment or sale**.
- [ ] An **itemization** of the amount sought: charge-off balance, post-charge-off interest, fees, and credits.
- [ ] Filed within the **3-year** statute of limitations for consumer credit transactions (CPLR 214-i).

### Checklist: default-proof requirements (CPLR 3215(f), 3215(j), 22 NYCRR 202.27-a)
Applies to clerk default applications in consumer credit transactions. Source: 22 NYCRR 202.27-a, https://www.courtrules.net/new_york/new-york-supreme-county-rules/rule-202-27-a (read Jan 1, 2027).
- [ ] **Original creditor plaintiff:** Affidavit of Facts by Original Creditor (202.27-a(c)).
- [ ] **Debt buyer plaintiff:** all of the following, as **separate** documents (202.27-a(d)):
  - Affidavit of Facts and Sale of Account by Original Creditor (UCS-CCR4)
  - Affidavit of Purchase and Sale of Account by Debt Seller, for **each** intermediate seller (UCS-CCR5)
  - Affidavit of Facts and Purchase of Account by Debt Buyer Plaintiff (UCS-CCR6)
- [ ] **Affirmation of Non-Expiration of Statute of Limitations** by counsel, in all consumer credit default applications (202.27-a(e)). CPLR 3215(j) adds this requirement for clerk defaults in consumer credit cases (see *JHPDE Fin. I, LLC v Harris*, 2024 NY Slip Op 24187).
- [ ] **The affidavits may not be combined** (202.27-a(f)).
- [ ] **Exhibits** (202.27-a(g)): credit agreement; bill of sale or assignment where applicable; original creditor business records showing the defendant's name, last four digits of the account, charge-off date and amount, date and amount of last payment, post-charge-off interest and fees less credits, and balance due at sale.
- [ ] A verified complaint may serve as the plaintiff's affidavit of facts only if it satisfies the required elements (202.27-a(h)).
- [ ] The clerk must refuse a non-compliant default application (202.27-a(i)).
- [ ] Business-records foundation (CPLR 4518(a)): does the witness show personal knowledge of the original creditor's record-keeping?
- [ ] Consumer-debt judgment interest rate is **2%** (CPLR 5004, effective for judgments entered on or after April 30, 2022); check whether the judgment papers state it.
- [ ] Additional Notice of Lawsuit (UCS-CCR1) mailed by the clerk, with at least 20 days elapsed before default (CPLR 306-d).

Red flags worth listing: a single combined affidavit from the debt buyer's own agent; no original-creditor affidavit; no assignment date or seller named; no exhibits; inconsistent names or signatures; an attorney verification without personal knowledge.

---

## 3. Dismissing an abandoned case: CPLR 3215(c)
**Rule:** "If the plaintiff fails to take proceedings for the entry of judgment within one year after the default, the court shall not enter judgment but shall dismiss the complaint as abandoned, without costs, upon its own initiative or on motion, unless sufficient cause is shown why the complaint should not be dismissed."

- Use when the defendant never appeared, no judgment was entered, and more than one year has passed since the default.
- The defendant does **not** need to show a reasonable excuse or meritorious defense; the plaintiff must show "sufficient cause" (a reasonable excuse for the delay and a meritorious claim).
- If the defendant appeared or participated later, waiver issues can arise; check the docket for any appearance, stipulation, or motion by the defendant.
- Reserve jurisdictional objections expressly if service was not personal.

### Computing the default date
Count calendar days, and if the last day falls on a Saturday, Sunday, or public holiday, the deadline moves to the next business day (General Construction Law §§ 24, 25-a).

**Personal delivery, CPLR 308(1):**
1. Time to appear or answer: **20 days** after delivery (CPLR 320(a)).
2. Default date: the day after the deadline passes.

**Substitute service, CPLR 308(2)** (delivery to a person of suitable age and discretion plus mailing):
1. Find the date **proof of service was filed**.
2. Service is complete **10 days after filing** of proof of service.
3. Time to appear or answer: **30 days** after service is complete (CPLR 320(a), 3012(c)).
4. Default date: the day after the deadline passes.

**Nail-and-mail, CPLR 308(4):** also complete 10 days after filing proof of service, with 30 days to answer; confirm the method on the affidavit of service.

**One-year deadline:** one year after the default date. If the plaintiff filed no application for a default judgment (and took no other proceeding for entry of judgment) by then, 3215(c) applies. Filing an additional-mailing affidavit or the court's notice is not a proceeding for entry of judgment; a motion or clerk application for default judgment is.

Worked example with made-up dates: proof of 308(2) service filed March 3; service complete March 13; 30 days later is April 12; if April 12 is a business day, default is April 13; one-year deadline April 13 of the next year.

### Packet contents
1. `templates/notice-of-motion-3215c.md`
2. `templates/affirmation-3215c.md`
3. `templates/memorandum-of-law-3215c.md`
4. Exhibits: docket printout, affidavit of service.

Get the return date and time from the court clerk (or the assigned part) and confirm the court's motion-filing rules **(verify)**.

---

## 4. CPLR 2106 affirmation instead of a notarized affidavit
Since January 1, 2024, **any person** may submit an affirmation in place of a notarized affidavit in a New York civil action. An affirmation has "the same force and effect" as an affidavit. A November 21, 2025 amendment added the "information and belief" clause; use the current form.

**Use this text exactly, word for word, above the signature:**

> I affirm this ___ day of ______, ____, under the penalties of perjury under the laws of New York, which may include a fine or imprisonment, that the foregoing is true, except as to matters alleged on information and belief and as to those matters I believe it to be true, and I understand that this document may be filed in an action or proceeding in a court of law.

- **Courts reject paraphrases.** In *Bellavia v. Hoppenstein* (2d Dep't 2026), an affirmation saying only "under penalties of perjury," without "under the laws of New York" and the potential penalties, was not in substantially the required form and was not considered. Do not shorten, reorder, or "simplify" the wording.
- Fill in the date on the day of signing. No notary is needed for affirmations or for the verification of a pleading.
- Sources: CPLR 2106, https://www.nysenate.gov/legislation/laws/CVP/2106; summary of the current text and *Bellavia*, https://www.estateofconfusion.com/new-york-will-allow-affirmations-to-be-used-by-any-person-in-a-civil-action/ (updated Dec 22, 2026).
- **Exception:** the NYSCEF registration form for an existing case still requires notarization (section 5).

---

## 5. NYSCEF e-filing for unrepresented litigants
Source: NYSCEF Unrepresented Litigants Fact Sheet, https://iappscontent.courts.state.ny.us/NYSCEF/live/help/UnrepresentedFactSheet.html (read Jan 1, 2027).

- E-filing is **optional** for people without an attorney. If you don't e-file, everything is on paper.
- E-filing is available only in certain courts, counties, and case types. A notice about e-filing served with the papers means it is available in that case.
- **Per-case account:** for a case already started against you, the account is tied to that case. With several cases, complete one registration per case (they can be notarized in one session).
- **Registration for an existing case (non-Family Court):**
  1. On NYSCEF, choose **Unrepresented Litigants**, then **Create an Account (Existing Case)**.
  2. Fill out the online form and print it.
  3. **Sign it in front of a notary.** Remote online notarization is allowed in New York (see `online-only-toolkit`). Tell the owner: "This is exactly how I do it: use [Proof](https://www.notarize.com), $25 for the first seal, available 24/7, about 7 minutes in practice."
  4. Email all pages to the E-Filing Resource Center at **nyscef@nycourts.gov** (fax 212-401-9146 also listed).
  5. User name and password usually arrive in **1-2 days**. For faster handling, write **"PLEASE EXPEDITE"** at the top of the form (the court's wording is "PLEASE EXPEDITE"; the commonly reported turnaround for expedited requests is 24-48 hours **(verify)**).
- **Fees:** pay by credit card (Visa, MasterCard, American Express). Typical Supreme Court amounts: **$95** Request for Judicial Intervention if no judge is assigned yet (once per case), plus **$45** per motion (NY County Supreme Court Help Center, "How to Make a Motion", https://www.nycourts.gov/legacypdfs/courts/1jd/supctmanh/HelpCenterForms/How_to_Make_a_Motion.pdf) **(verify current amounts)**.
- **Fee waiver:** if the owner can't afford the fees, apply for poor person relief under **CPLR 1101** before filing (https://www.nycourts.gov/help/representing-yourself-court/fee-waivers-poor-persons-relief).
- **Service:** once both sides participate in e-filing, papers are served and filed through NYSCEF. If the other side does not e-file, serve in the manner the court directs (for an OSC, as the signed order states). A party generally cannot serve their own papers; confirm who may serve **(verify)**.
- **Format:** upload each document as a separate PDF (PDF/A), named by document type.

---

## 6. Exemptions and lien basics (New York)
Details and Georgia comparisons: `judgments-vacatur-exemptions-ga-ny`.
- **Wage garnishment (income execution, CPLR 5231):** generally limited to **10% of gross income** (also limited by 25% of disposable earnings and a protected floor tied to the minimum wage). It must be served on the debtor before the employer.
- **Bank account floor:** a minimum balance is automatically protected (CPLR 5222(i); exempt-benefit floor under CPLR 5205(l)). Amounts are adjusted periodically, including a scheduled adjustment on April 1, 2027, so **check the current amount** at https://www.dfs.ny.gov/industry_guidance/exemption_from_judgments. The bank must send Exemption Claim Forms; return them within **20 days** (CPLR 5222-a).
- **Federal benefits:** banks must protect directly deposited federal benefits from the prior two months (31 C.F.R. Part 212).
- **Homestead (CPLR 5206):** equity in a primary residence is protected up to a county-tier amount that changes periodically; **check the current amount** for the county.
- **Judgment liens on real property:** a money judgment becomes a lien on the debtor's real property in a county when it is **docketed with that county clerk** (CPLR 5203). A Supreme Court judgment is docketed in the county where it was entered; a judgment from another county or a lower court becomes a lien elsewhere only after a transcript is filed there. The lien lasts 10 years and can be extended (CPLR 5203, 5014) **(verify)**. Liens are paid from equity on sale or refinance. Vacating the judgment removes its lien.
- **Judgment lifespan:** enforceable for 20 years (CPLR 211(b)). After payment, the creditor must file a satisfaction within 20 days (CPLR 5020).

---

## Templates
- `templates/osc-vacate-default.md`: proposed Order to Show Cause to vacate a default judgment, with interim stay.
- `templates/affirmation-support-osc.md`: supporting affirmation (CPLR 2106).
- `templates/proposed-verified-answer.md`: proposed verified Answer with affirmative defenses.
- `templates/memorandum-of-law-vacate.md`: memorandum of law outline for vacatur.
- `templates/notice-of-motion-3215c.md`: notice of motion to dismiss as abandoned.
- `templates/affirmation-3215c.md`: supporting affirmation for 3215(c).
- `templates/memorandum-of-law-3215c.md`: memorandum of law for 3215(c).

All templates are generic. Fill them only with facts from the owner's own case and docket.
