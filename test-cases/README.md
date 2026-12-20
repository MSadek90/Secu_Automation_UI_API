# Test Cases

The written test cases for each module. Every automated test comes from a case here, and every case says whether it is automated (R-47, `docs/AUTOMATION_SELECTION.md`).

## Layout

One file per module, e.g. `project.md`. A file changes only when the product rules change.

The actual result of each run is the Allure report, not these files.

## Case format

Each module file has two groups, Valid and Invalid. Each case starts with a summary row in its group's table, then a section with:

| Field | Meaning |
|---|---|
| ID | `<module letter>-<number>`, e.g. `P-01`. Never reused. |
| Group | Valid (the system must accept) or Invalid (the system must reject). Boundary values are split: the last accepted value is Valid, the first rejected value is Invalid. |
| Title | The behavior in a few words. |
| Priority | High: daily work stops if it breaks. Medium: a rule is broken but work continues. Low: cosmetic or rare. |
| Preconditions | What must exist before the steps (account, data). |
| Test data | The values used. Names that must be unique carry a timestamp. |
| Steps | Numbered actions. API cases name the request and its fields. |
| Expected result | What must happen. Exact message text only when it comes from the code. |
| Automation | One decision from R-47: Automate (API), Automate (UI), Manual, or Waiting, with the question that decided it. |
| Automated by | The test class and method, once written. |
| Source | Where the rule comes from in the application code. |

## Test data

- **Owned by the test:** the thing under test (e.g. a project). Each test creates its own, with a unique name.
- **Fixed reference data:** data that is costly or irreversible to create (a client sends a real SMS and email; a PMO is made by an upgrade that cannot be undone). It is created once on the demo, only read by tests, and its ids come from `.env`.

## Rules

- Write the case before the automated test. A test that has no case is not merged.
- When a rule in the product changes, change the case in the same pull request as the test.
