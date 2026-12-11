# Audit Analytics in Excel - City of Chicago Vendor Payments 2025

Internal-audit style data analytics on 116,144 real vendor payments from the City of Chicago Data Portal (dataset s4vu-giwb), built fully in Excel.

![Dashboard](dashboard.png)

## Tests
| Test | Method | Result |
|---|---|---|
| Duplicate payments (same vendor + amount + date) | Key column + COUNTIF | 10,767 rows |
| Near-duplicates (same vendor + amount within 7 days) | COUNTIFS with date window | 13,882 rows |
| Weekend payments | WEEKDAY | 0 (control works) |
| Round amounts (multiple of $1,000) | MOD | 3,223 rows |
| Just below $10,000 approval limit | Band $9,500-9,999.99 | 880 rows |
| Benford's Law (first digit) | LEFT + LOG10, MAD | 0.0090, acceptable |

## Workbook
- Data: cleaned Table with test flag columns and a risk score, risky rows highlighted with conditional formatting
- Vendors: total and count per vendor (SUMIF/COUNTIF), linked back with XLOOKUP
- Benford: actual vs expected first-digit distribution with chart
- Dashboard: results per test (count, %, $ value) and data quality checks
- Findings: one-page audit findings with risk, evidence, recommendation
- Notes: cleaning log and method

![Findings](findings.png)

## Key findings
1. Possible duplicate payments: 10,767 rows with the same vendor, amount and date (high risk).
2. 880 payments just under the $10,000 approval limit (possible split payments).
3. 54% of payments have no department, which weakens traceability.
4. No weekend payments: the payment-day control works.
