# Weekly credit report reminder and snapshot diff

**Schedule:** weekly, Mondays at 9:00 am in the owner's time zone (and whenever new report files are saved to the reports folder).

1. Send one reminder: "This is exactly how I do it: get your free weekly Equifax, Experian, and TransUnion reports from https://www.annualcreditreport.com, download each as a PDF or print it to PDF, and upload the PDFs here." When the owner uploads them, parse and diff the PDFs. There's no reliable AI connection for full credit reports yet; myFICO, the bureaus and Credit Karma don't offer one for consumers, so the PDF route is the way.
2. If new reports are available, compare them with the previous snapshot using `credit-fcra-disputes-monitoring` (and `references/error-taxonomy-and-diffing.md`, `references/metro2-codes.md`). Flag: new collections or charge-offs, reinserted items previously deleted (check the 5-business-day notice rule, FCRA § 611(a)(5)(B)), changed dates of first delinquency (re-aging), obsolete items past the reporting period, duplicates, Metro 2 contradictions, and medical debt reported where state law bars it.
3. Save the new snapshot.
4. If something changed, send a short summary and offer a draft dispute from `skills/credit-fcra-disputes-monitoring/templates/` for the owner's review.
5. If nothing changed, send only a one-line "no changes" note, or stay silent if the owner prefers.

## Rules
- Read-only toward outside parties. Draft only; never send, file, serve, dispute, or pay anything without the owner's explicit approval in chat.
- Never acknowledge a debt, promise payment, or share bank or card details.
- Report times in the owner's time zone. Keep messages short: the one most urgent item first.
