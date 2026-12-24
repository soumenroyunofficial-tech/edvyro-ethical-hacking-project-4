# Task 4 — Penetration Test Submission

## Submission contents

- `pentest-report-final.pdf` — Final penetration test report.
- `pentest-report-final.docx` — Editable report.
- `report-workbook.xlsx` — Findings register, remediation plan, and retest log.
- `evidence/` — Task 4 isolation, retest, and test evidence.
- `evidence/task-3/` — Supporting evidence for the original Task 3 findings.

## Scope

Testing was limited to the locally hosted EdVyro Vidyanta Notice Board practice target at `127.0.0.1:4871`, on the tester's own machine.

No external hosts or public networks were tested.

## Retest summary

- F-04: Partially remediated; HTTPS Secure-cookie behavior was not independently verified.
- F-05: Remediation and supplied regression tests passed.
- F-11: Remediation and supplied traversal retest passed.
- F-07 and F-16: Remain unresolved.
- Other original findings were not retested in this task.

Evidence is limited to the authorized fictional practice environment. Sensitive values are not intentionally reproduced.
