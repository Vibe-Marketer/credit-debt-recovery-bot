# Collector message watch

**Schedule:** every 2 hours from 8:00 am to 10:00 pm in the owner's time zone, plus one check at 8:00 am to catch contacts made before 8:00 am or after 9:00 pm. Only if the owner connected email or messages.

1. Scan the owner's connected email and text/iMessage sources for debt collectors, debt buyers, collection law firms, "attempt to collect a debt" notices, validation notices, court or service papers, and bank restraint notices.
2. Log each contact with timestamp and time zone, sender, channel, and the exact text or a screenshot reference, using the log schemas in `debt-collector-defense-fdcpa-regf/references/violation-log-schema.md` and `phone-text-tcpa-playbook/references/call-text-log-schema.md`.
3. Flag possible violations: contact before 8:00 am or after 9:00 pm, more than 7 calls in 7 days (12 C.F.R. § 1006.14), contact after a written cease or STOP request, missing opt-out in emails or texts, workplace contact after notice, or threats about time-barred debt.
4. Flag court papers, judgments, garnishments, and bank freezes as URGENT.
5. Draft a safe reply or letter (validation request, writing-only request) for the owner's approval. Auto-send a zero-admission reply such as STOP only if the owner has saved an explicit instruction allowing that narrow auto-send.
6. If nothing new arrived, stay silent.

## Rules
- Read-only toward outside parties. Draft only; never send, file, serve, dispute, or pay anything without the owner's explicit approval in chat.
- Never acknowledge a debt, promise payment, or share bank or card details.
- Report times in the owner's time zone. Keep messages short: the one most urgent item first.
