# API Test Coverage Matrix – E-commerce API

## 1. Purpose

This matrix maps API endpoints to their test scenarios and validation areas to track testing coverage.

## 2. API Coverage

| ID | HTTP Method | Endpoint | Test Scenario | Testing Type |
|---|---|---|---|---|
| API-001 | GET | /products | Retrieve all products | Positive |
| API-002 | GET | /products/1 | Retrieve product by valid ID | Positive |
| API-003 | GET | /products/99999 | Retrieve product using invalid ID | Negative |
| API-004 | GET | /products/abc | Retrieve product using non-numeric ID | Negative |
| API-005 | POST | /products/add | Create product with valid data | Positive |
| API-006 | POST | /products/add | Create product without title | Negative |
| API-007 | POST | /products/add | Create product with empty title | Negative |
| API-008 | POST | /products/add | Create product without category | Negative |
| API-009 | POST | /products/add | Create product with negative price | Boundary / Negative |
| API-010 | POST | /products/add | Create product with zero price | Boundary |
| API-011 | POST | /products/add | Create product with text as price | Negative |
| API-012 | PUT | /products/1 | Update complete product details | Positive |
| API-013 | PATCH | /products/1 | Update product price | Positive |
| API-014 | DELETE | /products/1 | Delete product | Positive |

## 3. Validation Areas

- HTTP status code validation
- Response body validation
- Response structure and data types
- Mandatory field validation
- Invalid input handling
- Boundary value validation
- Error message validation

## 4. Coverage Notes

- GET, POST, PUT, PATCH and DELETE methods are represented.
- Positive, negative and boundary scenarios are included.
- Test coverage should be updated as additional scenarios are executed.
- A listed scenario does not automatically mean it has passed execution.

## 5. Environment

**API:** DummyJSON public practice API  
**Tool:** Postman  
**Data Format:** JSON  
**Protocol:** REST

