# Automation testing: registration flow

No test code yet. This note lists what is worth automating later. The cases are in [../manual-testing/test-cases.md](../manual-testing/test-cases.md).

| Order | Cases | Why | Needs |
|---|---|---|---|
| 1 | TC-002, TC-003, TC-004 | Stable form checks. No account is created | E2E on the signup form |
| 2 | TC-005, TC-009 | Main path | An account per run, removed afterwards |
| 3 | TC-006, TC-012, TC-013 | Duplicate email, high risk | Account set up and removed through the published API |
| 4 | TC-010, TC-017, TC-018, TC-019 | Address data, hidden password, one account per email | A first manual run, because nobody has seen the account page |

Keep manual: TC-001 (look and keyboard order) and TC-015 (double click, timing makes it unreliable).

## Before any automation

- Approval to run against this public site, and no load on it.
- A way to delete every created account, also when a test fails.
- The password comes from the variable `QC_SIGNUP_PASSWORD`, never from the code.
