# QA-2: cross-check of the high-risk rules and cases

**Checked:** `testware.json` version 0.3 | **Date:** 2027-01-01 | Nothing was run, typed or submitted.

**Independence:** the reviewer's list was written before opening the testware, but after seeing the author's coverage summary.

**Later state:** this report describes version 0.3. Findings F1, F2, F5 and F6 were corrected in version 0.4, and F3 and F4 were answered and turned into cases or withdrawn rules. A re-check then found that TC-018 and TC-019 passed on an error page; version 0.5 corrects that.

## Verdict

Are the high-risk rules covered? **Partly.** Of 12 high-risk rules, 9 are covered (R-002 to R-006, R-008, R-011, R-012, R-015), 1 is partly covered (R-017) and 2 are not covered (R-013, R-014).

Correct F1 and F2 before the cases are published. F3 needs an answer from a person.

## Findings

| No | Severity | Location | Finding | Smallest fix |
|---|---|---|---|---|
| F1 | High, blocking | TC-006, TC-007, TC-012, TC-013 (R-006, R-008) | The precondition asks for "Signed out" and an account created with TC-009 without the clean-up. TC-009 ends signed in, and no step signs out. The clean-up "delete the existing account" needs a signed-in session, and no step says how to get one. A tester cannot run these as written, and accounts can stay on a public site. | Create the account in one browser profile and stay signed in there. Run the case in a private window. Delete the account from the first window. Write this into precondition and clean-up; the login form is then not needed. |
| F2 | Medium | TC-010 (R-017) | The expected result is "each line of the address has the value entered". A field that the checkout drops has no line, so the case passes. | Name the fields expected in both addresses: First name, Last name, Company, Address, Address2, City, State, Zipcode, Country, Mobile Number. A missing one is written down and raised as a question. |
| F3 | High, question | R-006, R-008, R-020; no case | The duplicate check is tested only on the signup form. Published Test Case 1 lists Email among the account page details, so that page may accept a registered address. Also, by the answer to question 7 an address is not taken until the account is created, so two visitors can both reach the account page with it. R-020 says "whether they can be changed", but question 11 does not ask that. R-020 is rated medium; I rate this part high. | Ask question A below. Then one case for each path. |
| F4 | High, open | R-013, R-014 | Two high-risk rules have no case. Questions 9 and 10 are open. | Answers to questions 9 and 10. |
| F5 | Low | TC-009, TC-010 data | Zipcode `00000` and Mobile Number `0000000000` are weak: a cut or default value can look right. | Zipcode `12345`, Mobile Number `5550100123`. |
| F6 | Low | TC-009 note (R-015) | "If a field does not accept a value, record BLOCKED" can be read to cover any failure of "Create Account". | Add: an error page, or no "ACCOUNT CREATED!" without a message on a field, is a FAIL. |

No finding on TC-002 to TC-005, TC-015 and TC-016: each would fail if its rule were broken. TC-015 already states the limit of its "one account" check.

## Questions for a person

- **A.** Must one email address have one account on every path: also when it is changed on the account page, or when two visitors submit the signup form with it before either creates the account? Yes, the second creation is refused (A), or leave it out and explore in a later run (B)? Proposal: A.
- **B.** Can an account be created with both checkboxes ("Sign up for our newsletter!", "Receive special offers from our partners!") unticked? Yes, it must be possible (A), or leave it out (B)? Proposal: A. Every case that creates an account ticks both.

## What is missing

| Area | Covered by | Gap | Risk | Proposed case or question |
|---|---|---|---|---|
| Rules | TC-002 to TC-016 | R-013, R-014 (F4) | High | Questions 9, 10 |
| States and order | TC-008, TC-014, TC-015 | G1: second account by account page or two visitors (F3). G6: back or reload after "ACCOUNT CREATED!" | High, Medium | Question A. Case: reload and go back, no error, no second account |
| Data | TC-009, TC-010 | G2: checkboxes unticked. G3: Title, Date of birth and checkbox values are never read back | Medium | Question B. G3: state as a limit; API cases are out of the approved plan |
| Security | TC-004, TC-008 | G4: that the stored password is the typed one is not proven (login is out). G5: a name with an apostrophe, other alphabets or markup is shown as typed | Medium | G4: state as a limit. G5: one case on "Logged in as" |
| Limits and formats | TC-002 to TC-004, TC-011 | Left out by the answer to question 4; other alphabets are in G5 | Low | none |
| Errors and outages | TC-006, TC-007 | G7: failure during "Create Account" | Low | Explore in a later run |
| Accessibility | TC-001 (signup form) | G8: keyboard and field names on the account page | Low | One keyboard case |
| Page | TC-001, TC-016 | G9: narrow window and zoom | Low | Explore in a later run |
| Browsers and devices | none | G10: not named, question 3 is open | Low | Question 3 |
| Roles and access | TC-008 | Not applicable: one role, a visitor | - | - |
| Integrations | none | Not applicable: no source names an outside system in this flow | - | - |
| Change | none | Not applicable: no change of the product is under test | - | - |
| Speed and load | none | Not applicable: out of the approved plan | - | - |

This review found 10 gaps (G1 to G10). It cannot prove that nothing else is missing.

## Checked from zero

- Signup form fields and `required` / `type="email"`: read with a GET of `/login`. Matches `test-basis.md`.
- Published Test Cases 1, 5 and 23: read with a GET of `/test_cases`. The quoted steps and "Email Address already exist!" match.
- Counts: 16 cases, 14 covered, 2 partly, 3 not covered, no case names an unknown rule.

**Not checked:** the account page (nobody has seen it); TC-001 keyboard order in a browser; the team's `testware.py` check and the Excel workbook (Python is missing on this machine).

## My own list, written before opening the testware

| # | Condition | In the testware |
|---|---|---|
| H1 | New name and email open the account page | TC-005 |
| H2, H3 | Empty or invalid input refused | TC-002 to TC-004 |
| H4, H5 | Registered email refused, also in other capitals | TC-006, TC-012, TC-013 (F1) |
| H6 | Name of only spaces refused | TC-011 |
| H7 | Email reusable after leaving the account page | TC-014 |
| H8, H9 | Account created and signed in; all fields offered | TC-009, TC-016 |
| H10 | Stored data equals entered data | TC-010, address only (F2, G3) |
| H11 | Double click gives one account | TC-015 |
| H12, H13 | Password hidden; required fields | Open, questions 10 and 9 |
| H14 | Checkboxes unticked | Missing (G2) |
| H15 | No second account by another path | Missing (F3, G1) |
| H16 | Back or reload after success | Missing (G6) |
| H17 | Stored password is the typed one | Missing (G4) |
