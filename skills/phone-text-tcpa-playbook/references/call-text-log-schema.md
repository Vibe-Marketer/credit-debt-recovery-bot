# Call, Text, Voicemail & iMessage Logging Schema

Log every collector call, voicemail, SMS, iMessage, and email into a single append-only JSONL or CSV file.

```json
{
  "log_id": "COMM-2026-0001",
  "timestamp_local": "2026-12-31T07:42:15-05:00",
  "timezone": "America/New_York",
  "direction": "inbound | outbound",
  "channel": "phone_answered | phone_missed | voicemail | sms | imessage | email",
  "from_number_or_address": "+1-800-555-0199",
  "to_number_or_address": "",
  "caller_id_display": "",
  "collector_company": "",
  "agent_name": "",
  "alleged_creditor": "",
  "account_ref": "",
  "prerecorded_or_ai_voice": false,
  "opt_out_method_provided": true,
  "consent_revoked_date": "YYYY-MM-DD | null",
  "writing_only_sent_date": "YYYY-MM-DD | null",
  "recording_saved_path": "",
  "recording_announced": true,
  "transcript_or_body": "",
  "potential_flags": [
    "before_8am_or_after_9pm",
    "7_in_7_exceeded",
    "post_stop_text",
    "prerecorded_after_revocation",
    "wrong_number_repeat",
    "missing_reg_f_opt_out",
    "third_party_disclosure"
  ]
}
```
