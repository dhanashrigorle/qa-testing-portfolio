# Functional Testing Strategy – E-commerce Application

## 1. Project Overview

This document outlines the functional testing strategy for a sample e-commerce application.

The objective is to validate critical business workflows and ensure that application features work as expected from an end-user perspective.

## 2. Scope of Testing

The following functional areas are included:

- User Registration and Login
- Product Listing and Product Details
- Product Search and Filtering
- Add to Cart and Remove from Cart
- Cart Quantity and Price Calculation
- Checkout Process
- Order Placement
- Order Confirmation

## 3. Testing Approach

Testing will follow a risk-based approach, prioritising business-critical user journeys.

Key testing activities:

- Requirement analysis
- Test scenario identification
- Test case design
- Positive and negative testing
- Boundary value analysis
- End-to-end workflow validation
- Defect reporting and retesting
- Regression testing

## 4. Critical End-to-End Scenarios

| ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| FT_001 | Login with valid credentials | User should log in successfully | High |
| FT_002 | Login with invalid password | Appropriate error message should appear | High |
| FT_003 | Search for an existing product | Relevant products should be displayed | Medium |
| FT_004 | Add a product to cart | Product should be added successfully | High |
| FT_005 | Update product quantity | Cart quantity and total should update correctly | High |
| FT_006 | Remove product from cart | Product should be removed successfully | Medium |
| FT_007 | Checkout with valid details | User should proceed to order confirmation | High |
| FT_008 | Checkout with missing mandatory details | Appropriate validation should appear | High |
| FT_009 | Place an order successfully | Order should be created successfully | High |
| FT_010 | Verify order confirmation | Correct order details should be displayed | High |

## 5. Risk-Based Testing Considerations

| Business Area | Potential Risk | Testing Focus |
|---|---|---|
| Login | Unauthorised access | Authentication and validation |
| Product Search | Incorrect product results | Search accuracy |
| Shopping Cart | Incorrect quantity or price | Cart calculations |
| Checkout | Invalid order submission | Mandatory field validation |
| Order Placement | Duplicate or failed orders | Order processing and confirmation |

## 6. Entry Criteria

- Requirements are available and reviewed.
- Test environment is accessible.
- Required test data is available.
- Build is deployed and ready for testing.

## 7. Exit Criteria

- Planned test scenarios have been executed.
- Critical and high-priority defects are resolved or reviewed.
- Retesting and regression testing are completed.
- Test execution results are documented.
- Outstanding risks are communicated to stakeholders.

## 8. Defect Management

Defects will be documented with:

- Defect ID
- Summary
- Environment
- Preconditions
- Steps to reproduce
- Actual result
- Expected result
- Severity and priority
- Supporting evidence

## 9. Deliverables

- Functional Test Scenarios
- Detailed Test Cases
- Test Execution Results
- Defect Reports
- Regression Test Summary
- Test Closure Summary

## 10. Conclusion

This strategy provides a structured approach to validating important e-commerce business workflows. It focuses on business risks, end-to-end user journeys, functional accuracy, and overall application quality.

**Note:** This is a sample portfolio project created for demonstration and learning purposes.
