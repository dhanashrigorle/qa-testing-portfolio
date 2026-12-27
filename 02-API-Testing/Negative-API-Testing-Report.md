# Negative API Testing Report – E-commerce API

## 1. Project Overview

This document captures negative API testing performed on the DummyJSON public API using Postman.

**Base URL:** `https://dummyjson.com`

**Endpoint under test:** `/products/add`

**HTTP Method:** POST

**Testing Tool:** Postman

## 2. Objective

To evaluate API behavior when invalid, missing, or boundary-value product data is submitted.

## 3. Negative Test Scenarios

| Test Scenario | Test Data | Actual Result | HTTP Status |
|---|---|---|---|
| Negative price | Price: -100 | API accepted the value | 201 |
| Zero price | Price: 0 | API accepted the value | 201 |
| Price as text | Price: "one hundred" | API accepted the value | 201 |
| Missing category | Category omitted | Product created without category | 201 |
| Missing title | Title omitted | Product created without title | 201 |
| Empty title | Title: "" | Product created with empty title | 201 |
| Invalid product ID | ID: 99999 | Product not found | 404 |
| Non-numeric product ID | ID: abc | Product not found | 404 |

## 4. Test Validation

Postman test scripts were used to validate:

- HTTP status codes.
- Product ID generation.
- Response properties.
- Response field values.
- Error messages for invalid product IDs.

## 5. Key QA Observations

1. The API accepts negative and zero prices.
2. The API accepts a price provided as text.
3. The API allows product creation without a category.
4. The API allows product creation without a title.
5. The API allows an empty product title.
6. Invalid product IDs return a 404 response.

## 6. Test Execution Summary

| Metric | Result |
|---|---:|
| Total scenarios documented | 8 |
| API methods covered | GET, POST |
| Successful HTTP responses observed | 6 |
| Not Found responses observed | 2 |
| Test assertions | Executed in Postman |

**Execution Note:** The above figures summarize observed API responses, not an independently verified pass/fail count for all eight scenarios.

## 7. Testing Limitations

- Testing was performed against the public DummyJSON practice API.
- The API may simulate create and update operations.
- No production database or real e-commerce business rules were verified.
- Business requirement validation is needed before classifying observations as defects.

## 8. Conclusion

The negative testing exercise helped identify how the API handles missing fields, empty values, invalid data types, boundary values, and invalid product identifiers.

The observed behavior should be compared with the actual business requirements before raising defects.

**Note:** DummyJSON is a practice API. These results demonstrate testing behavior and should not be treated as proof of production application behavior.


