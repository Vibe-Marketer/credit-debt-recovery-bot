# Metro 2 Field-Code Reference for Spotting Technical Credit Reporting Errors

*Adapted from `moov-io/metro2` (Apache-2.0; see `licenses/LICENSE-moov-metro2-Apache-2.0`) and CDIA Metro 2 reporting conventions. Use these codes to identify objective technical contradictions in credit reports.*

## 1. Key Account Status Codes (Base Segment, Field 17A)
| Code | Meaning | Common Technical Errors to Flag |
|---|---|---|
| `11` | Current account (0–29 days past due) | Reported alongside a non-zero `Amount Past Due` or negative `Payment Rating`. |
| `13` | Paid or closed account / zero balance | Reported with a **non-zero Current Balance** or **non-zero Amount Past Due**. |
| `61` | Paid in full, was a voluntary surrender | Non-zero balance remaining. |
| `62` | Paid in full, was a collection account, insurance claim, or govt claim | Non-zero balance remaining; or duplicate active collection still open. |
| `64` | Paid in full, was a charge-off | Non-zero balance remaining. |
| `65` | Paid in full, was a foreclosure | Non-zero balance remaining. |
| `71` / `78` / `80` / `82` / `83` / `84` | 30 / 60 / 90 / 120 / 150 / 180+ days past due | Reported on a closed/sold account or contradicting the 24-month Payment History Profile. |
| `88` | Claim filed with government for insured portion | Must have valid `Payment Rating`. |
| `93` | Account assigned to internal or external collections | Original creditor still reporting a balance after selling the debt (must be `$0` if sold/transferred). |
| `97` | Unpaid balance reported as a loss (charge-off) | Missing or shifted **Date of First Delinquency (DOFD)**; continuing to report monthly "late" status *after* charge-off on a closed account without lawful basis; or original creditor keeping a balance after selling the debt. |
| `DA` | Delete entire account (for reasons other than fraud) | Account remains visible or is reinserted without 5-day notice. |
| `DF` | Delete entire account due to confirmed fraud | Account remains visible. |

## 2. Compliance Condition Codes (Base Segment, Field 20)
| Code | Meaning | What to Check |
|---|---|---|
| `XB` | Account information disputed by consumer under FCRA | **FCRA § 623(a)(3) / FDCPA § 807(8):** Once you dispute a debt with a collector or furnisher, failing to report the account as disputed (`XB`) is itself a reportable violation. |
| `XC` | Completed investigation of FCRA dispute — consumer disagrees | Should be set if reinvestigation closed and consumer still disputes. |
| `XH` | Account previously in dispute — now resolved, reported by data furnisher | Check if furnisher prematurely cleared `XB` without resolving. |
| `XR` | Removes the most recently reported Compliance Condition Code | Flag if used to strip a valid dispute marker without resolution. |

## 3. Special Comment Codes (Base Segment, Field 19)
Common codes validated in `moov-io/metro2`:
- `AU`: Account paid in full for less than the full balance (settled). **Check:** Current Balance and Amount Past Due **must be $0**.
- `AW`: Affected by natural or declared disaster.
- `B`: Account payments managed by financial counseling program.
- `C`: Paid by co-maker / guarantor.
- `CH`: Guaranteed/Insured.
- `CO`: Loan modified.
- `M`: Account closed at credit grantor's request.
- `O`: Account transferred to another lender/servicer. **Check:** Original creditor's Current Balance **must be $0**.

## 4. High-Value Cross-Field Contradictions
1. **DOFD vs. Open Date / Purge Date:** DOFD (Field 25) cannot be *after* the Date Closed or *after* the Date of Last Payment that led to charge-off, and a debt buyer cannot reset DOFD to its own purchase/open date.
2. **Sold/Transferred Account with Balance:** If Special Comment `O` or narrative says "Transferred/Sold," Current Balance and Past Due MUST be `$0`.
3. **Closed/Paid/Settled with Past Due:** Status `13`, `62`, `64`, or Special Comment `AU` cannot have a positive `Amount Past Due`.
4. **Bankruptcy Discharge:** Discharged accounts must report `$0` balance, `$0` past due, and appropriate Consumer Information Indicator (CII), with no post-discharge monthly delinquencies.
