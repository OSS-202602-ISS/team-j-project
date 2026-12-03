# Execution Results / Manual Test Table

Required deliverable. It answers one question for the grader: **does it run, and how do you know?** Fill in one row per case you actually ran, including the ones that failed before you fixed them.

## How to run

```bash
python -m src.main --input data/assignments.csv --config config.yaml
python -m pytest
```

## Manual test table

Test date: 2026-12-03

| # | Case | Command / input | Expected | What actually happened | Pass? |
|---|---|---|---|---|---|
| 1 | Normal input | `python -m src.main` | Table with records meeting the threshold | Loaded 5 records, displayed 3 records, average 5.7, highest IPv6 Lab. | Yes |
| 2 | Empty input file | `--input data/empty.csv` | Clear result, no crash | Header-only CSV loaded successfully. Displayed 0 records, average 0.0, highest n/a. | Yes |
| 3 | Missing input file | `--input data/nope.csv` | Clear message naming the file without an unhandled traceback | Application terminated with FileNotFoundError and a Python traceback. | No |
| 4 | Threshold keeps nothing | `--config config_test.yaml` with `min_score: 999` | Empty table, count 0, no crash | Loaded 5 records and kept 0. Average 0.0, highest n/a. | Yes |
| 5 | Excel output | `--excel output/results.xlsx` | File exists and opens in Excel | Generated a 5,045-byte Excel file containing 3 records. Successfully opened and checked in Excel. | Yes |
| 6 | Filter overdue assignments by score | `data/assignments.csv` with scores 7, 1, 9, 0, 0 | Display records with scores of at least 1 | Displayed all 3 positive-score records and excluded both zero-score records. | Yes |

## Automated tests

```text
3 passed in 0.02s
```

## Test summary

- Manual tests executed: 6
- Manual tests passed: 5
- Manual tests failed: 1
- Automated tests passed: 3 out of 3
- Core Track A functionality works end to end.

## Known limitations

- Missing input files cause an unhandled FileNotFoundError.
- Overdue scores are predefined in the CSV and must be updated manually.
- The application does not automatically calculate days overdue from deadline dates.
- Upcoming assignments are not displayed.
- Filtering uses the score column rather than directly checking completion status or deadline dates.
- Automatic validation of assignment deadlines is not implemented.