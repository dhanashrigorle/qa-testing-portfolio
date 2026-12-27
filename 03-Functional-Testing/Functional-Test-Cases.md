# Functional Test Cases – E-commerce Application

## 1. Test Overview

**Project:** E-commerce Application  
**Testing Type:** Functional Testing  
**Test Level:** End-to-End and UI Functional Testing  
**Test Design Techniques:** Positive Testing, Negative Testing, Boundary Value Analysis  
**Environment:** Sample / Demo Application

---

## 2. Detailed Test Cases

### Module 1: User Login

#### TC_LOGIN_001 – Login with valid credentials

- **Priority:** High
- **Type:** Positive

**Preconditions:**
- User account is registered.
- Login page is accessible.

**Test Data:**
- Username: Valid registered username
- Password: Valid password

**Test Steps:**
1. Open the application.
2. Navigate to the Login page.
3. Enter a valid username.
4. Enter a valid password.
5. Click the Login button.

**Expected Result:**
- User should log in successfully.
- User should be redirected to the appropriate page.

#### TC_LOGIN_002 – Login with invalid password

- **Priority:** High
- **Type:** Negative

**Test Data:**
- Username: Valid registered username
- Password: Invalid password

**Test Steps:**
1. Open the Login page.
2. Enter a valid username.
3. Enter an incorrect password.
4. Click Login.

**Expected Result:**
- Login should fail.
- An appropriate error message should be displayed.
- User should remain unauthenticated.

#### TC_LOGIN_003 – Login with blank mandatory fields

- **Priority:** High
- **Type:** Negative

**Test Steps:**
1. Open the Login page.
2. Leave username and password blank.
3. Click Login.

**Expected Result:**
- Required field validation should be displayed.
- Login should not proceed.

---

### Module 2: Product Search

#### TC_SEARCH_001 – Search for an existing product

- **Priority:** Medium
- **Type:** Positive

**Test Data:** Existing product name.

**Test Steps:**
1. Open the product listing page.
2. Enter an existing product name in the search field.
3. Click Search or press Enter.

**Expected Result:**
- Relevant matching products should be displayed.
- Product details should match the search criteria.

#### TC_SEARCH_002 – Search for a non-existing product

- **Priority:** Medium
- **Type:** Negative

**Test Data:** Random product name that does not exist.

**Test Steps:**
1. Open the product listing page.
2. Enter a non-existing product name.
3. Submit the search.

**Expected Result:**
- No matching products should be displayed.
- A suitable no-results message should appear.

---

### Module 3: Shopping Cart

#### TC_CART_001 – Add product to cart

- **Priority:** High
- **Type:** Positive

**Preconditions:** Product is available.

**Test Steps:**
1. Open the product listing page.
2. Select an available product.
3. Click Add to Cart.
4. Open the shopping cart.

**Expected Result:**
- Selected product should appear in the cart.
- Product name, price and quantity should be displayed correctly.

#### TC_CART_002 – Update product quantity

- **Priority:** High
- **Type:** Positive

**Preconditions:** At least one product is available in the cart.

**Test Steps:**
1. Open the shopping cart.
2. Change the product quantity from 1 to 2.
3. Verify the displayed quantity.
4. Verify the updated subtotal.

**Expected Result:**
- Product quantity should be updated.
- Subtotal should be recalculated correctly.

#### TC_CART_003 – Remove product from cart

- **Priority:** Medium
- **Type:** Positive

**Preconditions:** A product is available in the cart.

**Test Steps:**
1. Open the shopping cart.
2. Click Remove for the selected product.
3. Verify the cart contents.

**Expected Result:**
- Selected product should be removed.
- Cart total should be updated correctly.
- An empty cart message should appear if no products remain.

---

### Module 4: Checkout and Order Placement

#### TC_CHECKOUT_001 – Checkout with valid details

- **Priority:** High
- **Type:** Positive

**Preconditions:** Cart contains at least one product.

**Test Steps:**
1. Open the shopping cart.
2. Click Checkout.
3. Enter valid delivery details.
4. Complete the required checkout information.
5. Continue to order review.

**Expected Result:**
- User should proceed successfully.
- Delivery details and order summary should be displayed correctly.

#### TC_CHECKOUT_002 – Checkout with missing mandatory details

- **Priority:** High
- **Type:** Negative

**Preconditions:** Cart contains at least one product.

**Test Steps:**
1. Open the shopping cart.
2. Click Checkout.
3. Leave mandatory delivery fields blank.
4. Attempt to continue.

**Expected Result:**
- Required field validation should be displayed.
- User should not proceed until mandatory information is provided.

#### TC_ORDER_001 – Successful order placement

- **Priority:** Critical
- **Type:** Positive

**Preconditions:**
- Cart contains an available product.
- Valid delivery and payment details are available.

**Test Steps:**
1. Proceed to checkout.
2. Enter valid delivery details.
3. Select an available payment method.
4. Review the order summary.
5. Confirm the order.

**Expected Result:**
- Order should be placed successfully.
- A unique order reference should be generated.
- Order confirmation should be displayed.
- Order details should be accurate.

---

## 3. Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases Designed | 11 |
| Executed | Not Executed |
| Passed | Not Executed |
| Failed | Not Executed |
| Blocked | Not Executed |

**Note:** Test execution results will be updated after execution against an actual test environment.

## 4. Important QA Considerations

During execution, also verify:

- Correctness of product prices and cart totals.
- Prevention of duplicate order submissions.
- Validation of mandatory fields.
- Consistency of order details between cart, checkout and confirmation.
- Appropriate error messages for invalid inputs.
- Behaviour when products become unavailable during checkout.

## 5. Conclusion

These test cases cover important e-commerce workflows using positive and negative testing approaches. They are designed to validate functional correctness, business rules and end-to-end user experience.

**Portfolio Disclaimer:** This is a sample QA portfolio project created for demonstration purposes.
