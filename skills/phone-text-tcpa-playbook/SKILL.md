---
name: "phone-text-tcpa-playbook"
description: "Use when handling live debt-collector phone calls, voicemails, SMS, iMessages, or emails; drafting safe never-admit scripts or auto-replies; checking GA/NY call recording laws; revoking TCPA consent or logging DNC/robocall/Reg F violations."
---
# Phone, Text & TCPA Collector Playbook

> **Legal Information, Not Legal Advice.** This skill provides practical scripts and statutory information under the TCPA (47 U.S.C. § 227; 47 C.F.R. § 64.1200), FDCPA/Reg F (12 C.F.R. Part 1006), and Georgia/New York recording statutes. It is not legal advice. For potential TCPA/FDCPA litigation ($500–$1,500 per unlawful call/text under 47 U.S.C. § 227(b)(3)), consult a consumer attorney.

## Hard Rules for Every Call, Text, or Email
1. **NEVER admit or acknowledge owing a debt.** Never say "yes, that's my account," "I know I owe it," or "I'll try to pay."
2. **NEVER promise a payment or make a "good-faith" $5/$25 payment.** In Georgia, a written acknowledgment or payment can revive an expired statute of limitations (O.C.G.A. §§ 9-3-110, 9-3-112; verified Dec 2026, https://law.justia.com/codes/georgia/title-9/chapter-3/article-6/section-9-3-112/). Even in New York—where CPLR § 214-i prevents revival of expired consumer credit SOLs (verified Dec 2026, https://www.nysenate.gov/legislation/laws/CVP/214-I)—non-consumer-credit contracts can still be revived in writing under NY General Obligations Law § 17-101 (verified Dec 2026, https://www.nysenate.gov/legislation/laws/GOB/17-101).
3. **NEVER give bank account numbers, routing numbers, debit card numbers, SSN, or employer details** on a collection call.
4. **ALWAYS push communication to writing** ("Please send everything in writing to my mailing address; phone calls and texts are inconvenient for me").
5. **No sovereign-citizen or pseudo-legal scripts.** Keep every word calm, brief, factual, and verifiable.

## 1. Call Recording Laws (Georgia, New York & Two-Party State Warning)
- **Georgia — One-Party Consent:** Lawful for a party to a wire, oral, or electronic conversation to record it without the other party's consent (**O.C.G.A. § 16-11-66(a)**; verified Dec 2026, https://law.justia.com/codes/georgia/title-16/chapter-11/article-3/part-1/section-16-11-66/).
- **New York — One-Party Consent:** Lawful for a party to a conversation (or with one party's consent) to record it; eavesdropping requires recording without *any* party's consent (**NY Penal Law §§ 250.00, 250.05**; verified Dec 2026, https://www.nysenate.gov/legislation/laws/PEN/250.05).
- **CRITICAL TWO-PARTY / ALL-PARTY STATE WARNING:** Debt-collector call centers are frequently located in all-party consent states (e.g., **California, Florida, Illinois, Maryland, Massachusetts, Pennsylvania, Washington, Connecticut, Delaware, Montana, New Hampshire**). Interstate calls can trigger the stricter state's law (e.g., California Penal Code § 632).
  - **Safest rule:** Either (a) state at the start of the call **"Just so you know, I'm recording this call for my records"** (if they stay on the line, they consented—and collectors almost always say "this call may be recorded" anyway), OR (b) do not secretly record interstate calls when you don't know the caller's state.

## 2. TCPA Rules & Consent Revocation (Updated Late 2026)
- **Autodialer / Prerecorded / Artificial Voice Calls & Texts (47 U.S.C. § 227(b)(1)(A)(iii)):** Prohibits making calls or texts to a cell phone using an Automatic Telephone Dialing System (ATDS) or an **artificial or prerecorded voice** (including AI-generated voices) without **prior express consent** (non-telemarketing/debt collection) or **prior express written consent** (telemarketing).
  - **Statutory damages:** **$500 per unlawful call/text**, trebled to **$1,500 per call/text** if willful or knowing (47 U.S.C. § 227(b)(3)).
- **Wrong-Number Calls:** If a collector calls/texts your cell phone looking for someone else using prerecorded/artificial voice or ATDS after you tell them it is a wrong number, every subsequent automated/prerecorded call is a strong TCPA claim.
- **Revocation of Consent (47 C.F.R. § 64.1200 — FCC 26-67, Oct 26, 2026):**
  - Under the FCC's **October 26, 2026** final rule (*Enhancing the Ability of Consumers To Control the Robocalls*, **91 FR 67214**, FCC 26-67, effective Nov 25, 2026; verified Dec 2026, https://thefederalregister.org/documents/2026-21821/enhancing-the-ability-of-consumers-to-control-the-robocalls), the FCC modified its earlier "revoke-all" framework: callers may treat a revocation as applying to the specific category of informational robocalls to which it was directed, and may designate an **exclusive, reasonable opt-out method** (such as replying `STOP` to a text).
  - **Practical takeaway:** Always (1) reply `STOP` (or use the exact opt-out method stated in the text/email) AND (2) specify clearly that you revoke consent for **all automated, prerecorded, and text-message communications** to your number, and follow up in writing if calls/texts continue past **10 business days**.
- **Do Not Call (DNC) Registry (47 C.F.R. § 64.1200(c)):** Covers telemarketing/solicitations, **not** pure debt collection—use FDCPA writing-only / cease-communication and TCPA prerecorded/consent-revocation rules for debt collectors.

## 3. Regulation F Texting & Email Rules (12 C.F.R. §§ 1006.6, 1006.14)
- Every collector email or text must provide a **clear and conspicuous opt-out** (12 C.F.R. § 1006.6(e)).
- No texts or emails before **8:00 a.m.** or after **9:00 p.m.** your local time (12 C.F.R. § 1006.6(b)(1)).
- Collectors cannot use a work email address they know or should know is provided by your employer (12 C.F.R. § 1006.22(f)(3)).

## 4. Exact Scripts, Safe Auto-Replies & Logging
- See `references/scripts-and-auto-replies.md` for word-for-word live call scripts, voicemail handling, and safe SMS/email auto-replies that **never acknowledge a debt**.
- See `references/call-text-log-schema.md` for the structured schema to log every call, voicemail, SMS, iMessage, and email.

## References & Attribution
- `references/scripts-and-auto-replies.md` — Word-for-word scripts, safe auto-replies, and two-party consent state checklist.
- `references/call-text-log-schema.md` — Call/text/voicemail/iMessage logging schema.
- `references/licenses/` — Original MIT license (`claude-legal`).

## Online tools
Give the owner exactly one recommendation per need, with no lists of alternatives or unvetted paid products. Follow `online-only-toolkit` under "One recommendation per need." For certified mail, use [CertifiedMailLabels.com](https://www.certifiedmaillabels.com/usps-certified-mail-online-we-print-and-mail-the-same-day) with Return Receipt Electronic. If a notary is actually required, use [Proof](https://www.notarize.com); New York court papers usually don't need a notary, so use a CPLR 2106 affirmation first.
