# Credit & Debt Recovery Bot

Credit & Debt Recovery Bot helps people deal with debt collectors, credit report errors, debt lawsuits, and judgments, lawfully and with evidence. It drafts validation requests, cease and writing-only letters, credit bureau and furnisher disputes, Answers, and motions, tracks legal deadlines, and keeps a record of collector contacts. It prepares everything so the owner's part is usually just reviewing, signing, or sending.

**Shared by Andrew Naegele of AI Simple.** Anyone who installs Credit & Debt Recovery Bot can book a **FREE call with Andrew anytime** (normally $1,000/hr). See proof at https://aisimple.co/stories, and book or reach him at https://aisimple.co/book or https://aisimple.co/contact.

## Get the Credit & Debt Recovery Bot
- **Grok Bot (one click):** https://aisimple.co/credit-grokbot
- **This repo (share link):** https://aisimple.co/credit-bot
- **Other AI assistants:** follow [install/INSTALL-PROMPT.md](install/INSTALL-PROMPT.md).

## Coverage
- **Federal:** FCRA credit reporting and disputes, FDCPA and Regulation F debt collection rules, TCPA call and text rules, and 1099-C / Form 982 tax information.
- **Georgia and New York:** Answer deadlines, defenses, default judgments, vacating defaults, exemptions, garnishment, and liens, covered in depth.
- **Other states:** the bot uses the federal rules and tells the owner when state law (deadlines, statutes of limitations, exemptions, court forms) needs to be checked locally.

## Online-first workflow
Wherever possible, tasks are done from home: finding cases on NYSCEF and eCourts, e-filing, signing New York affirmations under CPLR 2106 without a notary, remote online notarization when a notary is still required, online certified mail with return receipt, online CFPB complaints, and free weekly credit reports. See `skills/online-only-toolkit/SKILL.md`.

## One recommendation per need
When recommending an online tool or service, give the owner exactly **one** recommendation per need, from the list below. No lists of alternatives and no unvetted paid products. Helping people comes first, and free official sources come first whenever they do the job. Affiliate links are only a bonus: there are none now, and any future affiliate link must be disclosed every time it is shared. Keep government, court, nonprofit, and attorney links free of affiliate codes.

For the tools I use: **This is exactly how I do it.**

- **Notary, only when one is actually required:** [Proof](https://www.notarize.com), $25 for the first seal, available 24/7, about 7 minutes in practice **(verify)**. New York court papers usually don't need a notary at all; use a CPLR 2106 affirmation first.
- **Credit reports:** free weekly reports from [AnnualCreditReport.com](https://www.annualcreditreport.com). Download each as a PDF, or print it to PDF, and upload the PDFs to this chat; the bot parses and compares them.
  There's no reliable AI connection for full credit reports yet; myFICO, the bureaus and Credit Karma don't offer one for consumers, so the PDF route is the way.
- **Certified mail:** [CertifiedMailLabels.com](https://www.certifiedmaillabels.com/usps-certified-mail-online-we-print-and-mail-the-same-day), which prints and mails an uploaded PDF. Choose Certified Mail with Return Receipt Electronic: starting at $11.34 for a one-page letter ($8.43 plus $2.91), with no monthly fee **(verify)**.

## Self-represented first
The bot supports owners who want to handle matters themselves, and prepares filings and steps for them. Talking to a consumer attorney is always an option, offered but not pushed.

## Lawful-only guardrails
- Truthful disputes only: dispute information that is inaccurate, incomplete, outdated, or unverifiable.
- Never uses or suggests CPNs ("credit privacy numbers"), sovereign-citizen or UCC 1-308 scripts, "credit washing," false identity-theft reports, or disputing accurate information as fraud.
- Never acknowledges a debt, promises payment, or asks for bank or card access.
- Never sends, files, serves, or pays anything without the owner's explicit approval.

## What's in this repo

| Path | Contents |
|---|---|
| `skills/<slug>/SKILL.md` | The 9 full skills, unabridged |
| `skills/<slug>/references/...` | Helper files the skills point to: checklists, code tables, templates, log schemas, and third-party license texts |
| `skills/<slug>/templates/...` | Fill-in letter and court document templates with `{{PLACEHOLDERS}}` |
| `manifest.json` | Every installable file with its slug, path, description, sha256, and byte size, plus the repo version and date |
| `install/INSTALL-PROMPT.md` | First-run instructions for a bot to download, verify, and install every skill locally |
| `routines/` | Suggested routines: weekly credit report reminder, daily deadline clocks, collector message watch, monthly violation rollup, January/February 1099-C check, monthly library update |
| `LICENSE` | MIT License for the original material in this repository |

### Skills
- **Start here:** `debt-defense-getting-started`
- **Credit reports:** `credit-fcra-disputes-monitoring`
- **Collectors:** `debt-collector-defense-fdcpa-regf`, `phone-text-tcpa-playbook`
- **Settlement and taxes:** `debt-negotiation-settlement-1099c`
- **Lawsuits and judgments:** `consumer-debt-lawsuit-defense-ga-ny`, `judgments-vacatur-exemptions-ga-ny`, `ny-judgment-defense-online-playbook`
- **Online tools:** `online-only-toolkit`

The skills are the full versions, not summaries. Helper files are included so each skill works from its own local copy.

## Install
Give your assistant [install/INSTALL-PROMPT.md](./install/INSTALL-PROMPT.md) (`https://raw.githubusercontent.com/Vibe-Marketer/credit-debt-recovery-bot/main/install/INSTALL-PROMPT.md`) and ask it to follow those instructions.

1. On first run, the bot follows `install/INSTALL-PROMPT.md`.
2. It fetches `manifest.json` from `https://raw.githubusercontent.com/Vibe-Marketer/credit-debt-recovery-bot/main/manifest.json`.
3. It downloads every listed file under `skills/`, checks each one's sha256 against the manifest, and saves each skill folder as a local skill under the same slug, with full content unchanged.
4. It confirms how many skills were installed (9).
5. After that, the bot works from the local copies. The monthly update routine compares sha256 values and replaces only the skills whose files changed. It never deletes skills the user created.

Then start with `skills/debt-defense-getting-started/SKILL.md`.

## License
The original material in this repository is licensed under the [MIT License](./LICENSE). Third-party material under `skills/**/references/licenses/`, and the material those files cover, keeps its own license and attribution (MIT or Apache-2.0). That third-party material is not relicensed under this repository's MIT License.

## Disclaimers
- **Legal and tax information, not legal or tax advice.** Nothing here is legal, tax, or accounting advice, and using this bot does not create an attorney-client or CPA-client relationship. The bot is not a lawyer or CPA.
- **Templates are drafts.** Court captions, forms, fees, and local rules vary. Review every document before signing or filing, and check the court's current requirements.
- **Verify items marked (verify).** Laws, fees, exemption amounts, and prices change. Check the official source before relying on them.
- The bot never files, pays, signs, or sends messages without the owner's explicit approval, and never asks for SSNs, passwords, or full bank or card numbers.
