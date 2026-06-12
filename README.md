# Web Application Test Plan & Defect Analysis

A manual QA project covering functional, integration, and regression testing of a sample e-commerce web application (login, search, cart, and checkout modules).

---

## Project Overview

| Item | Detail |
|---|---|
| **Application Under Test** | Sample E-Commerce Web App (OpenCart Demo) |
| **Test Type** | Functional · Integration · Regression |
| **Total Test Cases** | 52 |
| **Defects Logged** | 12 |
| **Test Execution Status** | Completed |
| **Tools Used** | Jira (defect tracking) · Excel (test cases) · Manual testing |

---

## Repository Structure

```
web-app-test-plan/
│
├── test-cases/
│   ├── TC_Login_Module.csv           # 14 test cases — login & authentication
│   ├── TC_Search_Module.csv          # 10 test cases — search functionality
│   ├── TC_Cart_Module.csv            # 14 test cases — add/remove/update cart
│   └── TC_Checkout_Module.csv        # 14 test cases — checkout & order flow
│
├── bug-reports/
│   ├── BUG_REPORT_MASTER.csv         # All 12 defects with full details
│   └── sample-bug-screenshots/       # Evidence folder (described in bug report)
│
├── test-summary/
│   └── TEST_SUMMARY_REPORT.md        # Final test execution summary report
│
├── docs/
│   └── TEST_PLAN.md                  # Master test plan document
│
└── README.md
```

---

## Modules Tested

### 1. Login Module
- Valid/invalid credentials
- Empty field validation
- SQL injection attempt handling
- Session persistence after login
- Logout functionality

### 2. Search Module
- Keyword search accuracy
- Empty search handling
- Special characters in search
- Search result pagination
- Case-insensitive search

### 3. Shopping Cart Module
- Add single/multiple products
- Update quantity
- Remove items
- Cart persistence across sessions
- Price calculation accuracy

### 4. Checkout Module
- Guest vs registered user checkout
- Address form validation
- Payment method selection
- Order confirmation generation
- Empty cart checkout prevention

---

## Test Metrics

| Module | Total TCs | Passed | Failed | Blocked | Pass % |
|---|---|---|---|---|---|
| Login | 14 | 11 | 2 | 1 | 78.6% |
| Search | 10 | 9 | 1 | 0 | 90.0% |
| Cart | 14 | 12 | 2 | 0 | 85.7% |
| Checkout | 14 | 10 | 4 | 0 | 71.4% |
| **Total** | **52** | **42** | **9** | **1** | **80.8%** |

---

## Defect Summary

| Severity | Count |
|---|---|
| Critical | 2 |
| High | 4 |
| Medium | 4 |
| Low | 2 |
| **Total** | **12** |

---

## Key Findings

1. **Critical**: Checkout completes with expired credit card — no server-side validation
2. **Critical**: SQL injection in login field returns error 500 instead of safe message
3. **High**: Cart quantity allows negative values (e.g., -1 items)
4. **High**: Order confirmation email not triggered for guest checkout
5. **High**: Search returns results for deleted products
6. **High**: Checkout address form accepts invalid PIN codes

---

## Skills Demonstrated

- Test plan creation and scope definition
- Test case design (equivalence partitioning, boundary value analysis, negative testing)
- Defect lifecycle management — log → assign → verify → close
- Root cause analysis on 12 defects
- Test summary reporting with metrics and recommendations
- Jira workflow: severity, priority, reproduction steps, resolution status

---

## Author

**Maddisetty Bhagya Sri**  
B.Tech CSE (AI/ML) — Mohan Babu University  
[LinkedIn](https://www.linkedin.com/in/bhagya-sri-maddisetty-064102305/) · [GitHub](https://github.com/Bhagyasrimaddisetty)
