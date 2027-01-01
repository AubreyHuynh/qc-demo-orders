# Test suites

One suite for each step of the flow. A case is in exactly one suite and keeps its ID. The steps are in [test-cases.md](test-cases.md).

- **Smoke:** TC-005, TC-009, then TC-006 (it uses an account made with TC-009).
- **Regression:** all 20 cases.

A run submits data to a public site. Get approval first.

## Suite 1: Signup form (10)

| Case | Priority | Marks | Summary |
|---|---|---|---|
| TC-001 | P2 | Regression | The signup form shows its heading, two empty fields and the button, and can be reached by keyboard in that order |
| TC-002 | P1 | Regression | The form is not submitted when Name is empty |
| TC-003 | P1 | Regression | The form is not submitted when Email Address is empty |
| TC-004 | P1 | Regression | Text that is not an email address is refused in Email Address |
| TC-005 | P1 | Smoke, Regression | A name and a new email address lead to the account page |
| TC-006 | P1 | Smoke, Regression | An email address that is already registered is refused |
| TC-007 | P2 | Regression | After the refusal of a registered email address, a new one is accepted |
| TC-011 | P2 | Regression | A name made only of spaces is refused |
| TC-012 | P1 | Regression | An email address registered in small letters is refused when typed in capitals |
| TC-013 | P2 | Regression | An email address registered with capitals is refused when typed in small letters |

## Suite 2: Account page (6)

| Case | Priority | Marks | Summary |
|---|---|---|---|
| TC-008 | P2 | Regression | The account page cannot be opened without the signup form |
| TC-014 | P2 | Regression | An email address can be used again after the account page was left without creating the account |
| TC-016 | P2 | Regression | The account page offers every field and both checkboxes that the site names in its Test Case 1 |
| TC-017 | P1 | Regression | The password is not readable while it is typed on the account page |
| TC-018 | P1 | Regression | A registered email address entered on the account page does not create a second account |
| TC-019 | P1 | Regression | Of two visitors on the account page with the same new email address, only the first gets an account |

## Suite 3: Complete registration (3)

| Case | Priority | Marks | Summary |
|---|---|---|---|
| TC-009 | P1 | Smoke, Regression | A visitor who fills in all details gets an account and is signed in |
| TC-015 | P2 | Regression | A double click on "Create Account" creates one account without an error |
| TC-020 | P2 | Regression | An account is created with both checkboxes unticked |

## Suite 4: Data after registration (1)

| Case | Priority | Marks | Summary |
|---|---|---|---|
| TC-010 | P1 | Regression | The address entered at registration is shown as delivery and billing address in the checkout |
