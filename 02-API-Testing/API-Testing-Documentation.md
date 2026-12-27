# E-Commerce API Testing Portfolio

## 1. Project Overview

This project demonstrates practical API testing of an e-commerce application using the DummyJSON practice API.

The objective is to validate API endpoints, verify response data, check HTTP status codes, and perform automated response validations using Postman.

## 2. Tools and Technologies

- **API Testing Tool:** Postman
- **Practice API:** DummyJSON
- **Testing Technique:** Manual API Testing and Automated Response Validation
- **Scripting:** JavaScript (Postman scripts)
- **Data Format:** JSON

## 3. API Endpoints Covered

Base URL: `https://dummyjson.com`

| HTTP Method | Endpoint | Test Objective |
|---|---|---|
| GET | `/products` | Retrieve all products |
| GET | `/products/1` | Retrieve a product by ID |
| POST | `/products/add` | Create a new product |
| PUT | `/products/1` | Update product details |
| PATCH | `/products/1` | Update product price |
| DELETE | `/products/1` | Simulate product deletion |

## 4. Testing Scenarios

### GET – Retrieve All Products
- Verify HTTP status code.
- Validate response time.
- Verify response is valid JSON.
- Verify products data is available.
- Validate first product details.

### GET – Retrieve Product by ID
- Verify HTTP status code.
- Validate product ID.
- Verify product title is not empty.
- Verify product price is a positive number.

### POST – Create Product
- Verify HTTP status code 201.
- Validate product title.
- Verify product price.
- Verify generated product ID.

### PUT – Update Product
- Verify HTTP status code.
- Validate product ID.
- Verify updated product title.
- Verify updated product price.

### PATCH – Update Product Price
- Verify HTTP status code.
- Validate product ID.
- Verify updated price is 149.

### DELETE – Delete Product
- Verify HTTP status code.
- Validate deleted product ID.
- Verify product title is available in the response.
- Verify the response indicates deletion.

## 5. Automated Test Results

| API Request | Tests Passed |
|---|---:|
| GET – All Products | 5/5 |
| GET – Product by ID | 4/4 |
| POST – Create Product | 4/4 |
| PUT – Update Product | 4/4 |
| PATCH – Update Price | 3/3 |
| DELETE – Delete Product | 4/4 |
| **Total** | **24/24** |

## 6. Testing Approach

- Executed API requests using different HTTP methods.
- Validated HTTP status codes and response data.
- Checked JSON response structure and field values.
- Used Postman JavaScript scripts for automated assertions.
- Verified successful product creation and update responses.
- Validated the simulated deletion response.

## 7. Important Note

DummyJSON is a practice API. Create, update, and delete operations simulate API behavior and do not permanently modify the underlying product database.

## 8. Key Learning Outcomes

- Understanding REST API operations.
- Working with GET, POST, PUT, PATCH and DELETE methods.
- Validating API responses using Postman.
- Writing automated response tests using JavaScript.
- Understanding status codes and JSON response structures.

---

**Project Status:** Completed  
**Project Type:** Personal QA Portfolio Practice Project
