# Test Scenarios – SauceDemo E-commerce Application

## 1. Document Information

| Field | Details |
|---|---|
| Project | SauceDemo E-commerce Application |
| Document Type | Test Scenarios |
| Application URL | https://www.saucedemo.com/ |
| Prepared By | Dhanashri Gorle |
| Testing Type | Functional Testing |
| Status | Draft |

## 2. Objective

The objective of this document is to identify and define test scenarios for validating the core functionalities of the SauceDemo e-commerce application.

The scenarios cover positive, negative, boundary and end-to-end user workflows.

## 3. Preconditions

- SauceDemo application is accessible.
- A supported browser is available.
- Valid and invalid test credentials are available.
- The application is in a usable state.
- Test execution environment is ready.

## 4. Test Scenarios

### Module 1: Login

| Scenario ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| LOGIN_001 | Verify login using valid credentials. | User should successfully log in and navigate to the Products page. | High |
| LOGIN_002 | Verify login using an invalid username. | Appropriate error message should be displayed. | High |
| LOGIN_003 | Verify login using an invalid password. | Appropriate error message should be displayed. | High |
| LOGIN_004 | Verify login with blank username and password. | Required-field validation should be displayed. | High |
| LOGIN_005 | Verify login with blank username. | Appropriate validation message should be displayed. | High |
| LOGIN_006 | Verify login with blank password. | Appropriate validation message should be displayed. | High |
| LOGIN_007 | Verify login using a locked-out user account. | Login should be prevented and an appropriate error message should be displayed. | High |

### Module 2: Product Listing

| Scenario ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| PROD_001 | Verify successful navigation to the Products page after login. | Products page should be displayed successfully. | High |
| PROD_002 | Verify product names and descriptions. | Product information should be displayed correctly. | High |
| PROD_003 | Verify product prices. | Product prices should be displayed correctly. | High |
| PROD_004 | Verify product images. | Relevant product images should be displayed. | Medium |
| PROD_005 | Verify product details navigation. | Selected product details should be displayed. | Medium |

### Module 3: Product Sorting

| Scenario ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| SORT_001 | Sort products by Name (A to Z). | Products should be displayed in ascending alphabetical order. | Medium |
| SORT_002 | Sort products by Name (Z to A). | Products should be displayed in descending alphabetical order. | Medium |
| SORT_003 | Sort products by Price (Low to High). | Products should be displayed in ascending price order. | High |
| SORT_004 | Sort products by Price (High to Low). | Products should be displayed in descending price order. | High |

### Module 4: Shopping Cart

| Scenario ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| CART_001 | Add a single product to the cart. | Selected product should be added successfully. | High |
| CART_002 | Add multiple products to the cart. | All selected products should be added successfully. | High |
| CART_003 | Verify cart item count after adding products. | Cart badge should display the correct item count. | Medium |
| CART_004 | Remove a product from the cart. | Selected product should be removed successfully. | High |
| CART_005 | Verify cart contents after navigation between pages. | Previously added products should remain in the cart. | High |
| CART_006 | Remove all products from the cart. | Cart should display no products. | Medium |
| CART_007 | Verify product details and prices in the cart. | Cart information should match the selected products. | High |

### Module 5: Checkout

| Scenario ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| CHK_001 | Proceed to checkout with products in the cart. | Checkout information page should be displayed. | High |
| CHK_002 | Continue checkout with valid customer information. | User should navigate to the checkout overview page. | High |
| CHK_003 | Continue checkout with blank first name. | Appropriate validation message should be displayed. | High |
| CHK_004 | Continue checkout with blank last name. | Appropriate validation message should be displayed. | High |
| CHK_005 | Continue checkout with blank postal code. | Appropriate validation message should be displayed. | High |
| CHK_006 | Verify order summary before completion. | Selected products and price details should be displayed correctly. | High |
| CHK_007 | Verify item total and displayed total. | Price calculations should be accurate, including applicable tax. | High |

### Module 6: Order Confirmation

| Scenario ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| ORDER_001 | Complete checkout using valid information. | Order should be completed successfully. | High |
| ORDER_002 | Verify order confirmation message. | Appropriate order confirmation should be displayed. | High |
| ORDER_003 | Verify cart state after successful checkout. | Completed order items should no longer remain in the active cart. | Medium |
| ORDER_004 | Navigate back to the Products page after checkout. | User should be able to return to the Products page. | Medium |

## 5. End-to-End Test Scenarios

| Scenario ID | End-to-End Scenario | Expected Result | Priority |
|---|---|---|---|
| E2E_001 | Login → Browse Products → Add Product → View Cart → Checkout → Complete Order. | Complete shopping workflow should execute successfully. | High |
| E2E_002 | Login → Add Multiple Products → Remove One Product → Checkout. | Cart should contain only the remaining selected products. | High |
| E2E_003 | Login → Sort Products → Select Product → Add to Cart → Complete Checkout. | Product sorting and checkout workflow should function correctly. | High |

## 6. Test Coverage Summary

The following modules are covered in this document:

- Login
- Product Listing
- Product Sorting
- Shopping Cart
- Checkout
- Order Confirmation
- End-to-End User Workflows

## 7. Testing Approach

The scenarios will be used for:

1. Manual test execution.
2. Functional validation.
3. Positive and negative testing.
4. Regression testing.
5. Playwright automation of selected scenarios.
6. AI-assisted test design exploration using Claude.

## 8. Important Notes

- Expected results should be validated against actual application behaviour.
- Any unexpected behaviour should be documented as a defect.
- Test scenarios should be reviewed and updated when application functionality changes.
- AI-generated test suggestions must be reviewed by the QA engineer before execution.

---

**Prepared By:** Dhanashri Gorle

**Project:** QA Testing Portfolio

**Application:** SauceDemo

**Document Status:** Draft
