# Test plan: Test cases for the registration flow

**Document ID:** TP-QA-1-01
**Version:** 1.0
**Date:** 2026-12-30
**Test object and build:** Registration flow of https://www.automationexercise.com/login, build not available
Publication copy of the plan as first written. Later decisions are in the Q&A of `test-cases.md`.

## Summary

| Topic | Content |
|---|---|
| Objective | A set of test cases that a stranger can follow, for the way from the form "New User Signup!" to a created account |
| In scope | 5 parts: signup form, account information, address information, account creation and its message, state right after registration |
| Out of scope | Login form, running any test, automated tests, API cases, load and security scans, account deletion except as a cleanup note |
| Highest risks | Risk 1: the second step cannot be seen in view-only mode. Risk 2: there is no requirement document. Risk 3: later runs create accounts on a public site |
| Manual and automated | All cases are written for a person. No automation in this round |
| Environment and data | Public website, view only. Synthetic example data in the cases; no account is created |
| Done when | Every rule in scope has a case or an open question, and the high-risk cases are cross-checked |

## 1 Introduction

### 1.1 Purpose

This plan fixes what the test cases cover.

### 1.2 General information

A visitor registers in steps. The form "New User Signup!" takes a name and an email address. The page "ENTER ACCOUNT INFORMATION" takes the account and address details. The button "Create Account" leads to "ACCOUNT CREATED!", and "Continue" leads to the site with "Logged in as username". The site describes these steps itself in its Test Case 1.
What is new in this release, how the site is built and who uses it: not known yet, the requester can answer.

### 1.3 Related documents

| No | Document | Version and place | Note |
|---|---|---|---|
| 1 | Signup form | https://www.automationexercise.com/login, read 2026-12-30 | Test basis, observed |
| 2 | Published Test Case 1 "Register User" and Test Case 5 "Register User with existing email" | https://www.automationexercise.com/test_cases, read 2026-12-30 | Test basis for the steps and messages |
| 3 | Published API 11 "POST To Create/Register User Account" | https://www.automationexercise.com/api_list, read 2026-12-30 | Supporting source for the field list |
| 4 | Testware workbook | Not written yet, follows after approval | Matrix, test cases and Q&A |

### 1.4 Test scope

| Function | Rules | Priority | In scope | Reason when it is out |
|---|---|---|---|---|
| Signup form: name, email, button Signup, existing email | Numbered in the analysis | High | Yes | None |
| Account information: title, name, email, password, date of birth, two checkboxes | Numbered in the analysis | High | Yes | None |
| Address information: first and last name, company, address, address 2, country, state, city, zipcode, mobile number | Numbered in the analysis | High | Yes | None |
| Account creation: button Create Account, message, Continue | Numbered in the analysis | High | Yes | None |
| Right after registration: "Logged in as" with the user name | Numbered in the analysis | Medium | Yes | None |
| Login form | None | None | No | Excluded by the requester |
| Account deletion | None | None | No | Not registration. Cases name it only as cleanup |
| Registration through the API | None | None | No | The request is about the page |

**Test levels:** System for each page, acceptance for the complete flow.

**Assumptions:** The published test cases describe the current behaviour. If that is wrong, the expected results taken from them change.

**Regression:** Not in scope: nothing is run. Cases that suit a regression set will be marked.

**Defects expected:** No basis for an estimate, and nothing is run.

### 1.5 Constraints

| Constraint | Effect on testing | What we do |
|---|---|---|
| View only: nothing is typed or submitted | The account and address page appears only after the signup form is submitted. Opening `/signup` directly shows the login and signup page again | Use the published sources, or material from the requester (question 1) |
| No requirement document | Limits, required fields and error texts have no source | Record a question. No invented expected result |
| No context bot for this website | Nobody can answer how it works inside | Use public pages only, and mark assumptions |

### 1.6 Risks

| No | Risk | Likelihood | Impact | Prevention | If it happens | Owner |
|---|---|---|---|---|---|---|
| 1 | Cases for the second step do not match the real fields, lists and messages | High | High | Question 1: screenshots from the requester | Mark these details as open in the matrix, correct them later | QA |
| 2 | An expected result is treated as a requirement although it is only published or observed behaviour | Medium | High | Name the source of every rule, question 2 | Set the rule to open and ask | QA |
| 3 | A later run creates accounts or enters personal data on a public site | Medium | High | Synthetic data and a cleanup note in every case that creates an account | Stop the run and delete the account | Whoever runs the cases, after approval |
| 4 | Product: an existing email can be registered again, or registration fails without a message | Not known yet | High | Positive and negative cases for these rules | Ticket after a later run | QA |

## 2 Requirements for test

| Requirement | Rules | Risk | Planned cases | Test type |
|---|---|---|---|---|
| QA-1, signup form | Not numbered yet | High | Not known yet | Functional, user interface |
| QA-1, account information | Not numbered yet | High | Not known yet | Functional, user interface |
| QA-1, address information | Not numbered yet | High | Not known yet | Functional, user interface |
| QA-1, account creation | Not numbered yet | High | Not known yet | Functional, data |
| QA-1, right after registration | Not numbered yet | Medium | Not known yet | Functional |

More than 10 cases are expected in total. The number follows from the rules, not the other way round.

## 3 Test strategy

This section says what the cases will cover. Running them is not part of this request.

### 3.1 Test types

#### 3.1.1 Function testing

| Topic | Plan |
|---|---|
| Objective | Each rule has cases for valid and invalid input |
| Technique | Equivalence classes and boundaries for fields, a decision table for required fields, state transitions for the steps, error guessing for back, refresh and double click |
| Completion criteria | Every rule has at least one case or an open question. Every high-risk rule has a positive and a negative case |
| Special considerations | A boundary gets a case only when its limit has a source |

#### 3.1.2 User interface testing

| Topic | Plan |
|---|---|
| Objective | Texts, placeholders, default values, lists and button names are as in the source |
| Technique | One checklist case for each page |
| Completion criteria | Each page in scope has its checklist |
| Special considerations | There is no design. The second page depends on question 1 |

#### 3.1.3 Data and integration testing

| Topic | Plan |
|---|---|
| Objective | The entered data belongs to the created account |
| Technique | Cases read the data back on a page, such as the user name after registration and the address in the checkout, which the published Test Case 23 describes |
| Completion criteria | Each group of entered data has a read-back, or a note that no page shows it |
| Special considerations | No database access |

#### 3.1.4 Business cycle testing

Not in scope: no source names a process over time for registration.

#### 3.1.5 Performance testing

Not in scope: no target was given, and this is a public website that must not get load.

#### 3.1.6 Security and access control testing

Not in scope: no security test on a public website without permission. Two simple points stay in function testing: the password is masked, and an existing email is refused.

#### 3.1.7 Regression testing

Not in scope: nothing is run. Suitable cases get a mark for later.

#### 3.1.8 Compatibility and accessibility testing

Not in scope: no browser list was given (question 3). The cases do not depend on a browser. Keyboard order and visible labels are in the page checklists.

### 3.2 Test stages

| Test type | Component | Integration | System | Acceptance | Run by |
|---|---|---|---|---|---|
| Function | developers | no | yes, cases only | yes, cases only | Nobody in this request |
| User interface | developers | no | yes, cases only | no | Nobody in this request |
| Performance | developers | no | no | no | Nobody |
| Security and access | developers | no | no | no | Nobody |
| Regression | developers | no | no | no | Nobody |

### 3.3 Test environment and data

| Stage | Environment and address | Build and how it is deployed | Differences from production | Outside systems | Owner |
|---|---|---|---|---|---|
| Writing cases | Public website, treated as production, view only | Not available | None, it is the public site | Not known yet | Not known yet, the requester can answer |

| Data or account | Used for | Created by | Removed by |
|---|---|---|---|
| Synthetic names, addresses and email patterns, written in the cases | Examples for a later run | QA, as text only | Nothing to remove |
| Already registered email address | Precondition of the existing-email cases | Not created now. A later run prepares it | Whoever runs the cases |

### 3.4 Entry, exit and suspension criteria

| Criterion | Measured by | Met when |
|---|---|---|
| Entry | Agreement on this plan | The plan is agreed. Without screenshots of the account page, the published sources are used |
| Exit | Matrix, check of the testware, cross-check | Every rule has a case or an open question, the testware check reports no error, high-risk cases are cross-checked |
| Suspend | Contradiction between sources about a high-risk rule | One such contradiction is found |
| Resume | Answer of the requester | The contradiction is decided |
