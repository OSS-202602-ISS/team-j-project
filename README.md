# Student Assignment Deadline Tracker

> A command-line tool that helps university students identify overdue assignments using predefined overdue scores.

**Team J** · rupeshsherpa, Bipinnep12, gireepuzan-pro · Track: **A only**

## 1. What this tool does

The application reads student assignment records, filters them using a configurable minimum score, and displays the results.

| Stage | In this template | In our project |
|---|---|---|
| Input | CSV file + config.yaml | Assignment records from data/assignments.csv and settings from config.yaml |
| Process | src/process.py | Filter records by minimum score and calculate count, highest score and average |
| Output | Terminal table, optional Excel file | Overdue assignment table, summary statistics and optional Excel export |

The score represents predefined days overdue. Completed and upcoming assignments in the sample dataset have a score of zero.

## 2. Run it

**Windows (lab PC): use a cmd terminal.**

```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m src.main
```

After activating the virtual environment, the terminal prompt starts with `(.venv)`.

**macOS / Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.main
```

The same run with every option:

```bash
python -m src.main --input data/assignments.csv --config config.yaml --excel output/results.xlsx
```

### Example output

Using the sample assignment records dated December 3, 2026:

| Name | Score |
|---|---:|
| Chapter 11 Assignment | 7 |
| Arduino Project | 1 |
| IPv6 Lab | 9 |

```text
3 record(s) kept - average 5.7, highest Ipv6 Lab
```

### Configuration

The `config.yaml` file contains:

```yaml
title: "Student Assignment Deadline Tracker"
min_score: 1
```

Change `min_score` to adjust the filtering threshold.

No API keys or external accounts are required to run this application.

## 3. Your two blanks

Both required functions in [src/process.py](src/process.py) have been implemented.

1. `filter_records(records, min_score)` - returns records with scores greater than or equal to the configured minimum score.
2. `summarize(records)` - calculates the number of filtered records, the highest-scoring record and the average score.

Run the automated tests:

```bat
python -m pytest
```

Verified result on December 3, 2026:

```text
3 passed in 0.02s
```

Six manual test cases were also executed. Five passed and one failed because missing input files produce an unhandled exception.

See [docs/manual-test-table.md](docs/manual-test-table.md) for detailed results.

## 4. Difficulty tracks

- **Track A (required): Completed core implementation.** Both processing functions are implemented, the project uses its own assignment dataset and configuration, and the application runs successfully.
- **Track B (optional): Not implemented.** Automatic deadline calculations, additional filtering rules and advanced input validation are outside the current scope.

### Known limitations

- Overdue scores must be updated manually.
- Deadline dates are not automatically evaluated.
- Upcoming assignments are not displayed.
- Filtering relies on scores rather than directly evaluating completion status.
- Missing input files produce a Python traceback.

## 5. Repository map

```text
config.yaml                Application settings
data/assignments.csv       Assignment dataset
src/main.py                Application entry point
src/io_utils.py            Input and output helpers
src/process.py             Filtering and summary functions
tests/test_process.py      Automated tests
docs/project-plan.md       Project scope, roles and schedule
docs/manual-test-table.md  Manual execution results
THIRD_PARTY.md             Third-party libraries and licenses
AI_USAGE.md                AI usage documentation
CONTRIBUTING.md            Team contribution rules
requirements.txt           Project dependencies
LICENSE                    Project license
```

## 6. Team rules (from the syllabus)

- **No direct pushes to main.** Work on a feature branch, create a pull request, receive teammate approval and then merge.
- **Every team member must understand the submitted code**, including code suggested by AI.
- Record meaningful AI usage in `AI_USAGE.md`.
- Do not commit secrets, personal data or internal school material.

### Team members

| GitHub username | Role | Contribution |
|---|---|---|
| rupeshsherpa | PM / Developer | Project planning, filtering and summary functions, integration testing |
| Bipinnep12 | Documentation | Assignment CSV preparation and input integration |
| gireepuzan-pro | Reviewer | Output title and threshold configuration |

## 7. Stuck?

Ask for help in this order:

1. Ask AI for explanations.
2. Read the library recipe cards and course FAQ.
3. Ask your teammates.
4. Ask the instructor.

## 8. Submission checklist

- [x] Working source code, run with a single command
- [x] README.md updated with purpose, instructions and example
- [x] LICENSE - team name and year filled in
- [x] requirements.txt - pinned versions verified
- [x] THIRD_PARTY.md - directly declared libraries and licenses documented
- [x] AI_USAGE.md - meaningful AI usage recorded
- [x] docs/project-plan.md updated
- [x] docs/manual-test-table.md - execution results recorded
- [x] 3+ issues, 3+ team pull requests, 1+ pull request per person
- [x] 1+ round of peer review among teammates
- [x] python -m pytest passes