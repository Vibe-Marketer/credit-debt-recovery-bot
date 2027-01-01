# Credit Report Parsing, Diffing & Error Taxonomy

*Adapted from `errata` (MIT; see `licenses/LICENSE-errata-MIT`) and `claude-legal` (MIT; see `licenses/LICENSE-claude-legal-MIT`).*

## 1. Snapshot & Diff Workflow (Weekly or Monthly Pulls)
For each pull from AnnualCreditReport.com (Equifax, Experian, TransUnion):
1. Parse the PDF uploaded by the owner (downloaded as PDF or printed to PDF) and save the raw PDF with naming convention: `YYYY-MM-DD_<bureau>.pdf` (e.g., `2026-12-31_equifax.pdf`).
2. Extract structured tradelines: `creditor_name`, `account_number_masked`, `account_type`, `status`, `open_date`, `dofd`, `date_last_payment`, `balance`, `past_due`, `credit_limit_or_high_balance`, `remarks`, `collector_original_creditor`.
3. Diff against prior snapshot to immediately catch:
   - **New collection or charge-off** (triggers FDCPA 30-day validation check if collector hasn't sent Reg F notice).
   - **Reinsertion** of a previously deleted tradeline (check for mandatory 5-business-day written notice under 15 U.S.C. § 1681i(a)(5)(B)).
   - **DOFD shift ("re-aging")** — DOFD moved forward compared to an earlier snapshot.
   - **Balance inflation** — unauthorized fees/interest added by a debt buyer.
   - **New hard inquiry** without permissible purpose (15 U.S.C. § 1681b).

## 2. Prioritized Error Taxonomy (Evidence-Backed Only)
| Priority | Error Class | Legal Basis | Required Evidence |
|---|---|---|---|
| **P1 (Critical)** | **Obsolete tradeline (>7 yrs from DOFD)** | 15 U.S.C. § 1681c(a), (c) | Report excerpt showing DOFD > 7 yrs + 180 days ago (or original creditor statement showing earlier DOFD). |
| **P1 (Critical)** | **Re-aging (altered DOFD)** | 15 U.S.C. §§ 1681c(c), 1681s-2(a)(5) | Prior credit report snapshot or original creditor statement showing earlier DOFD. |
| **P1 (Critical)** | **Unlawful reinsertion** | 15 U.S.C. § 1681i(a)(5)(B) | Prior CRA deletion letter + current report showing item back + lack of 5-day notice. |
| **P1 (Critical)** | **Mixed file / not yours / identity theft** | 15 U.S.C. §§ 1681e(b), 1681c-2 | Proof of identity, FTC IdentityTheft.gov report ONLY if genuine identity theft. |
| **P2 (High)** | **Duplicate collection / double balance** | 15 U.S.C. § 1681e(b), § 1681i | Side-by-side excerpts showing OC with non-zero balance + debt buyer, or two collectors for same original account. |
| **P2 (High)** | **NY medical debt on credit report** | NY Public Health Law § 4925 | Proof of NY residence + medical collection entry on report. |
| **P2 (High)** | **Cross-bureau contradiction** | 15 U.S.C. § 1681e(b), § 1681i | Excerpts from EQ/EX/TU showing conflicting DOFD, balance, dates, or status for same account. |
| **P3 (Standard)** | **Metro 2 technical error / missing dispute flag** | 15 U.S.C. §§ 1681i, 1681s-2(a)(3) | Report excerpt showing paid/closed status with balance, or missing `XB` dispute remark after written dispute. |
| **P3 (Standard)** | **Wrong personal info / outdated addresses** | 15 U.S.C. § 1681i | Copy of government ID and utility bill showing current correct name/address. |

## 3. Round Tracking & Deadlines
- Log every dispute with: `dispute_id`, `date_mailed`, `tracking_number`, `date_delivered`, `statute`, `bureau_or_furnisher`, `items_disputed`, `due_date_30d`, `due_date_45d`, `outcome`, `next_action`.
- **Never** send multiple overlapping disputes to the same bureau during an open 30-day investigation — doing so lets the CRA legally extend the clock from 30 to **45 days** (15 U.S.C. § 1681i(a)(1)(B)).
