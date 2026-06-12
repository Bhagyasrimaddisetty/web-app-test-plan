# TEST PLAN — Web Application QA (E-Commerce)

**Document Version:** 1.0  
**Prepared By:** Maddisetty Bhagya Sri  
**Date:** June 2025  
**Application Under Test:** Sample E-Commerce Web Application (OpenCart Demo)

---

## 1. Objective

To verify that the core functional modules of the e-commerce web application — Login, Search, Shopping Cart, and Checkout — work correctly under expected and unexpected conditions, and to identify and document all defects before release.

---

## 2. Scope

### In Scope
- Login and authentication module
- Product search functionality
- Shopping cart operations (add, update, remove, persist)
- Checkout and order placement flow

### Out of Scope
- Payment gateway integration (live transactions)
- Admin panel functionality
- Mobile responsiveness
- Performance and load testing

---

## 3. Test Approach

| Test Type | Description |
|---|---|
| **Functional Testing** | Verify each feature works as per requirements |
| **Integration Testing** | Verify data flow between modules (e.g., cart → checkout) |
| **Negative Testing** | Invalid inputs, boundary conditions, empty fields |
| **Regression Testing** | Re-verify fixed defects do not reappear |

**Technique:** Equivalence Partitioning, Boundary Value Analysis, Error Guessing

---

## 4. Entry & Exit Criteria

### Entry Criteria
- Application deployed and accessible on test environment
- Test cases reviewed and approved
- Test data prepared

### Exit Criteria
- All 52 test cases executed
- All Critical and High defects resolved or deferred with sign-off
- Test summary report prepared

---

## 5. Test Environment

| Component | Details |
|---|---|
| Browser | Chrome 124, Firefox 125 |
| OS | Windows 11 |
| Application URL | OpenCart Demo (https://demo.opencart.com) |
| Defect Tool | Jira |
| Test Case Tool | Microsoft Excel / CSV |

---

## 6. Test Deliverables

| Deliverable | Location |
|---|---|
| Test Cases | `/test-cases/` |
| Bug Reports | `/bug-reports/BUG_REPORT_MASTER.csv` |
| Test Summary Report | `/test-summary/TEST_SUMMARY_REPORT.md` |

---

## 7. Roles & Responsibilities

| Role | Name |
|---|---|
| Test Designer & Executor | Maddisetty Bhagya Sri |

---

## 8. Risk & Mitigation

| Risk | Mitigation |
|---|---|
| Demo environment downtime | Test during off-peak hours; document expected behavior |
| Incomplete requirements | Use industry-standard e-commerce behavior as baseline |
| Flaky UI state | Re-execute failed TCs twice before logging as defect |

---

## 9. Test Schedule

| Activity | Duration |
|---|---|
| Test planning & case design | 2 days |
| Test execution — Login & Search | 1 day |
| Test execution — Cart & Checkout | 1 day |
| Defect logging & analysis | 1 day |
| Test summary report | 0.5 days |
| **Total** | **5.5 days** |
