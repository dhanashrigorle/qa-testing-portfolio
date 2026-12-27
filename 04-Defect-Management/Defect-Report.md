# Defect Report – E-commerce Application

## 1. Overview

This document demonstrates a structured approach to identifying, documenting, tracking, and reporting software defects during testing.

**Application:** E-commerce Application  
**Module:** Shopping Cart / Checkout  
**Testing Type:** Functional Testing  
**Environment:** QA  
**Test Data:** Sample data for portfolio demonstration

## 2. Sample Defect Report

| Field | Details |
|---|---|
| Defect ID | BUG-001 |
| Defect Title | Order is placed even when payment fails |
| Module | Checkout |
| Severity | Critical |
| Priority | High |
| Environment | QA |
| Status | Open |
| Reported By | QA Tester |
| Defect Type | Functional |

## 3. Preconditions

- User is logged in.
- At least one product is added to the cart.
- User proceeds to checkout.
- Payment failure scenario is available.

## 4. Steps to Reproduce

1. Log in to the application.
2. Add a product to the shopping cart.
3. Navigate to the checkout page.
4. Enter valid delivery details.
5. Select a payment method.
6. Trigger a payment failure.
7. Observe the order status.

## 5. Expected Result

- The application should display a payment failure message.
- The order should not be confirmed.
- The user should be able to retry payment.
- No successful order confirmation should be generated.

## 6. Actual Result

The application displays an order confirmation even though the payment transaction has failed.

## 7. Business Impact

- Customers may believe an order has been successfully placed.
- Order and payment records may become inconsistent.
- This could lead to customer complaints and operational issues.

## 8. Evidence

Screenshots and supporting logs should be attached when available. No real customer information should be included.

## 9. Recommendation

Validate the payment transaction status before confirming the order. Ensure that an order is confirmed only after successful payment processing.

## 10. QA Notes

This is a sample defect created for portfolio demonstration. It does not represent a defect discovered in a live production application.
