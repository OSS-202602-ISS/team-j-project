# Third-Party Open Source Used

Required deliverable. List **every** library your tool depends on, with the license it is distributed under and what you use it for.

| Library | Version | License | What we use it for |
|---|---|---|---|
| pandas | 3.0.5 | BSD-3-Clause | Reading assignment CSV files into records |
| PyYAML | 6.0.3 | MIT | Reading application settings from config.yaml |
| rich | 15.0.0 | MIT | Displaying formatted assignment tables in the terminal |
| openpyxl | 3.1.5 | MIT | Exporting assignment results to Excel through pandas |
| loguru | 0.7.3 | MIT | Logging application activities |
| python-dotenv | 1.2.3 | BSD-3-Clause | Loading optional environment variables |
| pytest | 9.1.1 | MIT | Automated testing of filtering and summary functions |

## What each license asks of you

- **MIT / BSD-3-Clause:** Preserve the applicable copyright notices, license terms and disclaimers when redistributing the software.
- BSD-3-Clause also prohibits using contributors' names to endorse derived products without permission.
- If you add a library under a **copyleft** license (GPL, AGPL), stop and ask the instructor first.

## How to check a library's license in 30 seconds

1. Find the repository from the library's PyPI page: Project links -> Source.
2. Check the license information in the repository.
3. Open the LICENSE file to confirm the license terms.
4. If you cannot find any license at all, do not use the library - ask the instructor.

## Dependency verification

- All seven directly declared dependencies use pinned versions.
- Installed versions were checked on December 3, 2026.
- Running `python -m pip check` returned `No broken requirements found`.
- The unused requests dependency was removed because the project does not use an API.
- No additional libraries were introduced beyond the course template.