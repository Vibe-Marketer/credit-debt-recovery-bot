# FDCPA / Regulation F Violation Log Schema

Maintain one structured log (JSONL or CSV) for all third-party collector contacts. Preserving contemporaneous, timestamped evidence makes attorney review fast and maximizes leverage.

## Fields
```json
{
  "event_id": "FDCPA-2026-0001",
  "timestamp_local": "2026-12-31T21:14:00-05:00",
  "timezone": "America/New_York",
  "channel": "phone | voicemail | sms | imessage | email | mail | credit_report",
  "collector_name": "",
  "collector_phone_or_email": "",
  "agent_name_or_id": "",
  "alleged_creditor": "",
  "account_ref": "",
  "debt_in_sol": "yes | no | unknown",
  "validation_notice_received_date": "YYYY-MM-DD | null",
  "dispute_or_cease_sent_date": "YYYY-MM-DD | null",
  "summary_or_verbatim_quote": "",
  "suspected_violations": [
    "15 USC 1692c(a)(1) after-hours",
    "12 CFR 1006.14(b)(2) >7 calls in 7 days",
    "15 USC 1692g(b) collection during validation pause",
    "12 CFR 1006.26(b) threat to sue on time-barred debt",
    "15 USC 1692e(8) failed to report disputed",
    "15 USC 1692c(c) post-cease contact"
  ],
  "evidence_files": ["screenshot.png", "recording.m4a", "certified_receipt.pdf"],
  "fdcpa_1yr_deadline": "2027-12-31"
}
```

## Attorney Handoff Packet Checklist
1. Chronological violation log (exported CSV/PDF).
2. Copies of all collector letters, envelopes (showing postmarks), emails, and SMS/iMessage screenshots.
3. Certified mail receipts and USPS tracking/delivery confirmations for your dispute/cease letters.
4. Call log screenshots showing 7-in-7 frequency or before-8am/after-9pm timestamps.
5. Credit report excerpts showing missing `XB` dispute notation or reporting before 14-day wait period.
