# Requirement Traceability Matrix (RTM) – E-commerce Application

## 1. Project Overview

**Project:** E-commerce Application  
**Document:** Requirement Traceability Matrix  
**Testing Type:** Functional Testing

## 2. Objective

The purpose of this RTM is to map business requirements to corresponding test cases and ensure that all identified requirements have test coverage.

It also helps identify missing test coverage and track testing progress.

## 3. Requirement Traceability Matrix

| Requirement ID | Requirement Description | Test Case ID | Priority | Coverage |
|---|---|---|---|---|
| REQ_001 | User should log in with valid credentials | TC_LOGIN_001 | High | Covered |
| REQ_002 | System should reject invalid login credentials | TC_LOGIN_002 | High | Covered |
| REQ_003 | System should validate blank login fields | TC_LOGIN_003 | High | Covered |
| REQ_004 | User should search for existing products | TC_SEARCH_001 | Medium | Covered |
| REQ_005 | System should handle products with no search results | TC_SEARCH_002 | Medium | Covered |
| REQ_006 | User should add products to cart | TC_CART_001 | High | Covered |
| REQ_007 | User should update product quantity | TC_CART_002 | High | Covered |
| REQ_008 | User should remove products from cart | TC_CART_003 | Medium | Covered |
| REQ_009 | User should proceed to checkout with valid details | TC_CHECKOUT_001 | High | Covered |
| REQ_010 | System should validate mandatory checkout fields | TC_CHECKOUT_002 | High | Covered |
| REQ_011 | User should place an order successfully | TC_ORDER_001 | Critical | Covered |

## 4. Traceability Summary

| Metric | Count |
|---|---:|
| Total Requirements | 11 |
| Requirements with Test Coverage | 11 |
| Requirements without Test Coverage | 0 |
| Total Mapped Test Cases | 11 |

**Requirement Coverage: 100%**

Calculation:

Requirement Coverage = (Requirements with mapped test cases / Total requirements) × 100

## 5. Traceability Review

The following checks should be performed during RTM review:

- Every requirement should have at least one mapped test case.
- Critical business requirements should receive appropriate test coverage.
- Test cases should be updated when requirements change.
- Missing or outdated mappings should be identified.
- Requirements should be reviewed during regression planning.

## 6. Important Notes

- This RTM is based on sample e-commerce requirements created for portfolio demonstration.
- All 11 requirements have corresponding test cases in this sample.
- Coverage indicates that test cases are designed and mapped; it does not mean execution has passed.
- Actual requirement sign-off and execution status should be maintained separately.

## 7. Conclusion

The RTM provides requirement-level visibility into test coverage and helps ensure that important business functionalities are not missed during testing.

**Portfolio Disclaimer:** This is a sample QA document created for demonstration purposes.
