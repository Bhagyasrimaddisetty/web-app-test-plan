# TEST SUMMARY REPORT
## Web Application QA — E-Commerce Platform

**Prepared By:** Maddisetty Bhagya Sri  
**Date:** June 2025  
**Application Under Test:** Sample E-Commerce Web Application (OpenCart Demo)  
**Test Cycle:** Cycle 1 — Functional, Integration & Regression Testing

---

## 1. Executive Summary

Testing of the e-commerce web application across 4 core modules has been completed. A total of 52 test cases were executed over a 5.5-day test cycle. 42 test cases passed, 9 failed, and 1 was blocked. 12 defects were identified and logged in Jira — 2 Critical, 4 High, 4 Medium, and 2 Low severity. All Critical and High severity defects require resolution before the application can be considered release-ready.

---

## 2. Test Scope Covered

| Module | Test Type | Covered |
|---|---|---|
| Login & Authentication | Functional, Security (basic), Negative | ✅ |
| Product Search | Functional, Negative | ✅ |
| Shopping Cart | Functional, Integration, Boundary | ✅ |
| Checkout & Order Placement | Functional, Integration, Negative | ✅ |

---

## 3. Test Execution Summary

| Module | Total TCs | Passed | Failed | Blocked | Pass Rate |
|---|---|---|---|---|---|
| Login | 14 | 11 | 2 | 1 | 78.6% |
| Search | 10 | 9 | 1 | 0 | 90.0% |
| Cart | 14 | 12 | 2 | 0 | 85.7% |
| Checkout | 14 | 10 | 4 | 0 | 71.4% |
| **Total** | **52** | **42** | **9** | **1** | **80.8%** |

---

## 4. Defect Summary

### By Severity

| Severity | Count | Defects |
|---|---|---|
| Critical | 2 | BUG-001 (SQL Injection), BUG-002 (Expired Card) |
| High | 4 | BUG-003 (Negative Qty), BUG-004 (Guest Email), BUG-005 (Deleted Product Search), BUG-006 (Invalid PIN) |
| Medium | 4 | BUG-007 (Broken Image), BUG-008 (Cart Total), BUG-009 (Max Qty), BUG-010 (Contrast) |
| Low | 2 | BUG-011 (No Spinner), BUG-012 (Placeholder) |
| **Total** | **12** | |

### By Status

| Status | Count |
|---|---|
| Open | 12 |
| Fixed | 0 |
| Closed | 0 |

### By Module

| Module | Defect Count |
|---|---|
| Login | 2 (BUG-001, BUG-010) |
| Search | 2 (BUG-005, BUG-007) |
| Cart | 3 (BUG-003, BUG-008, BUG-009) |
| Checkout | 5 (BUG-002, BUG-004, BUG-006, BUG-011, BUG-012*) |

---

## 5. Root Cause Analysis Summary

| Root Cause Category | Defect Count | Defects |
|---|---|---|
| Missing server-side validation | 4 | BUG-001, BUG-002, BUG-003, BUG-006 |
| Stale/inconsistent data | 2 | BUG-005, BUG-007 |
| Incomplete business logic | 2 | BUG-004, BUG-009 |
| Frontend/UX issues | 3 | BUG-008, BUG-010, BUG-012 |
| Race condition / state management | 1 | BUG-011 |

**Key Insight:** 4 of 12 defects (including both Critical ones) share the same root cause — missing server-side input validation. Implementing a server-side validation layer would have prevented 33% of all defects found.

---

## 6. Test Coverage Analysis

### Tested
- Valid and invalid input combinations for all 4 modules
- Boundary value conditions (empty, zero, negative, max values)
- Basic security inputs (SQL injection, XSS — TC_LGN_007, TC_LGN_008)
- Integration flows (cart → checkout, login → cart persistence)
- Cross-session and cross-tab behavior

### Not Tested (Out of Scope)
- Performance under load
- Mobile responsiveness (except noted in BUG-012)
- Payment gateway live transactions
- Admin panel workflows
- Accessibility audit (beyond BUG-010 observation)

---

## 7. Key Risks & Recommendations

### 🔴 Critical — Must Fix Before Release

**1. SQL Injection Vulnerability (BUG-001)**  
A SQL injection string in the login form returns a 500 error with partial DB information. This is a security vulnerability. Immediate fix: implement parameterised queries throughout the data access layer.

**2. Expired Credit Card Accepted at Checkout (BUG-002)**  
Orders are completing with expired cards due to missing server-side validation. This will result in failed payment settlements and customer disputes. Immediate fix: enforce server-side card expiry check via payment gateway API.

### 🟠 High — Fix Before Release

**3. Guest Checkout Confirmation Email (BUG-004)**  
Guests receive no order confirmation. Impacts customer trust and creates support burden. Fix the email dispatch condition to use order_email field.

**4. Cart Accepts Negative Quantities (BUG-003)**  
Negative quantities produce negative totals. Add min=1 validation server-side and client-side.

### 🟡 Medium — Fix in Next Iteration

- BUG-005: Remove deleted products from search index on deletion
- BUG-006: Enforce PIN code format validation server-side
- BUG-009: Add stock-level check at add-to-cart stage

---

## 8. Sign-off Recommendation

| Recommendation | Condition |
|---|---|
| ❌ **NOT recommended for release** | Current state — 2 Critical, 4 High defects open |
| ✅ **Recommended for release** | After BUG-001, BUG-002, BUG-003, BUG-004, BUG-005, BUG-006 resolved and verified |

---

## 9. Test Artifacts

| Artifact | Location |
|---|---|
| Test Plan | `/docs/TEST_PLAN.md` |
| Login Test Cases (14) | `/test-cases/TC_Login_Module.csv` |
| Search Test Cases (10) | `/test-cases/TC_Search_Module.csv` |
| Cart Test Cases (14) | `/test-cases/TC_Cart_Module.csv` |
| Checkout Test Cases (14) | `/test-cases/TC_Checkout_Module.csv` |
| All Bug Reports (12) | `/bug-reports/BUG_REPORT_MASTER.csv` |

---

*Report prepared by Maddisetty Bhagya Sri — June 2025*
