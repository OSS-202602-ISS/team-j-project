# Project Plan

Required deliverable, written in Chapter 11 and updated as things change.
Keep it to this one page.

In Chapter 11, copy your team's `[Team plan]` issue (in `practice-pr`) into
this file:

| `[Team plan]` issue | This file |
|---|---|
| Topic | 1. The tool - One sentence |
| Track | 1. The tool - Track |
| Input / Process / Output | 2. Scope |
| Libraries (whitelist only) | 3. Open source we plan to use |
| Roles | 4. Team and roles |

## 1. The tool

- **Name**: Student Assignment Deadline Tracker
- **One sentence**: A tool that reads student assignment records and displays overdue assignments to help university students manage their deadlines.
- **Category**: management
- **Track**: A only
  - A = required for every team: a small tool built with whitelist libraries (fill the two blanks)
  - B = challenge, optional: Track A plus one extension of your own tool

## 2. Scope - input, one processing step, output

| | Our project |
|---|---|
| **Input** | A CSV file containing subjects, assignment names, deadlines, completion status and predefined overdue scores. |
| **Processing step** | Filter assignment records with scores of at least 1 and calculate the count, highest score and average score. |
| **Output** | A formatted terminal table showing overdue assignments and a summary of their scores. |

**Definition of done**: one run command, one input, one output result.
Anything beyond that is track B, not the baseline.

The original scope included upcoming assignments. For Track A, the implemented scope was simplified to overdue assignment filtering using predefined scores. Automatic deadline calculations are outside the current scope.

## 3. Open source we plan to use

| Library | Why we need it | On the whitelist? |
|---|---|---|
| pandas | Read assignment data from a CSV file. | yes |
| rich | Display assignment results in a formatted terminal table. | yes |

The originally planned python-dateutil library is not directly used for deadline calculations in the current implementation.

One row for each library. For example: `| pandas | reads servers.csv | yes |`

Libraries not covered in class have a recipe card - read it before you add one.

## 4. Team and roles

Write GitHub usernames (for example @gildong-hong). In a team of two or three,
one person can take two roles. Roles can rotate later. If roles change, update
this table.

| Role | Who |
|---|---|
| PM | @rupeshsherpa |
| Developer | @rupeshsherpa |
| Documentation | @Bipinnep12 |
| Reviewer | @gireepuzan-pro |

## 5. Schedule

| Chapter | What we finish |
|---|---|
| 11 | Repository set up, plan written, 3 issues opened, first feature branch |
| 12 | Core feature works end to end (the two blanks are filled) |
| 13 | Peer review, error handling, documentation complete, tests pass |
| Final submission | Complete required submission documents, individual contribution reports and peer evaluation according to course instructions |

## 6. Risks

| What could go wrong | What we will do about it |
|---|---|
| Input contains incorrect or outdated overdue scores. | Check and update the CSV scores before running the application. |
| Required CSV columns are missing or invalid. | Check the input file structure and document current validation limitations. |