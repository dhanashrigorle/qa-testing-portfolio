# E-commerce API Testing – Documentation

## 1. Project Overview

This project demonstrates REST API testing of an e-commerce application using **Postman** and the DummyJSON public API.

The objective is to validate API endpoints, HTTP status codes, response data, response structure, and basic business rules through automated test scripts.

## 2. Tools and Technologies

- **API Testing Tool:** Postman
- **API:** DummyJSON
- **Protocol:** REST API
- **Data Format:** JSON
- **Test Scripting:** JavaScript (Postman Tests)

## 3. API Test Coverage

| HTTP Method | Test Scenario | Endpoint |
|---|---|---|
| GET | Retrieve all products | `/products` |
| GET | Retrieve product by ID | `/products/1` |
| POST | Create a new product | `/products/add` |
| PUT | Update product details | `/products/1` |
| PATCH | Update product price | `/products/1` |
| DELETE | Delete a product | `/products/1` |

## 4. Test Execution Summary

| API Request | Passed Assertions |
|---|---:|
| GET – Get All Products | 5/5 |
| GET – Get Product by ID | 4/4 |
| POST – Create New Product | 4/4 |
| PUT – Update Product | 4/4 |
| PATCH – Update Product Price | 3/3 |
| DELETE – Delete Product | 4/4 |
| **Total** | **24/24** |

**Execution Result: 24 assertions passed out of 24.**

## 5. Validation Performed

The following validations were performed:

- HTTP status code validation.
- Response time validation.
- JSON response format validation.
- Response structure and data type validation.
- Product ID validation.
- Product title validation.
- Product price validation.
- Product creation and update response validation.
- Product deletion response validation.

## 6. Key Observations

- GET requests successfully retrieved product information.
- POST request returned a successful product creation response.
- PUT request returned updated product details.
- PATCH request returned the updated product price.
- DELETE request returned a successful deletion response.
- Postman test scripts helped automate response validations.

## 7. Important Note

This project uses DummyJSON, a public practice API. POST, PUT, PATCH, and DELETE operations simulate API behavior and do not represent permanent changes to a real e-commerce database.

## 8. Project Files

The exported Postman collection is available in this folder.

It contains the API requests and associated test scripts used for this practice project.

---

**Created as part of my Software QA Testing Portfolio.**
