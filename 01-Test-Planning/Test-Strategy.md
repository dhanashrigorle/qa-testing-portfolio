# Test Strategy – SauceDemo E-commerce Application

## 1. Document Information

| Item | Details |
|---|---|
| Project Name | SauceDemo E-commerce Testing |
| Document Type | Test Strategy |
| Application | SauceDemo |
| Application URL | https://www.saucedemo.com/ |
| Testing Approach | Manual and Automation Testing |
| Automation Tool | Playwright |
| AI Tools | Claude AI and Playwright MCP |
| Document Status | Initial Draft |

## 2. Project Overview

SauceDemo is a sample e-commerce web application that allows users to log in, browse products, add products to a shopping cart and complete the checkout process.

The purpose of this testing project is to validate the application's functionality, identify potential defects and evaluate the user experience.

This project will also explore how Playwright, Claude AI and MCP can support modern software testing activities.

## 3. Testing Objectives

The main objectives are:

- Validate the application's core functionalities.
- Verify login functionality with valid and invalid credentials.
- Validate product listing and sorting functionality.
- Verify add-to-cart and remove-from-cart operations.
- Validate shopping cart information.
- Verify the checkout process.
- Identify functional issues and unexpected application behaviour.
- Explore browser automation using Playwright.
- Evaluate AI-assisted testing using Claude AI.

## 4. Scope of Testing

### In Scope

The following application features will be covered:

| Module | Testing Coverage |
|---|---|
| Login | Valid login, invalid login and error messages |
| Products | Product listing and product information |
| Sorting | Product sorting options |
| Shopping Cart | Add and remove products |
| Cart Validation | Product details and cart information |
| Checkout | Customer information and checkout validation |
| Order Confirmation | Successful order completion |

### Out of Scope

- Payment gateway integration.
- Real financial transactions.
- Performance and load testing.
- Security penetration testing.
- Third-party integrations not available in the demo application.

## 5. Testing Types

The following testing types are planned:

1. Functional Testing
2. Positive Testing
3. Negative Testing
4. UI Validation
5. End-to-End Testing
6. Regression Testing
7. Exploratory Testing
8. Automation Testing

## 6. Test Approach

Testing will be performed in the following stages:

### Stage 1 – Requirement Understanding

- Explore application features.
- Understand expected application behaviour.
- Identify testable functionalities.
- Prepare test scenarios.

### Stage 2 – Test Design

- Prepare detailed test cases.
- Identify positive and negative scenarios.
- Identify boundary and edge cases.
- Define expected results.

### Stage 3 – Test Execution

- Execute planned test scenarios.
- Compare actual results with expected results.
- Record pass and fail status.
- Report identified defects.

### Stage 4 – Automation Testing

- Automate selected scenarios using Playwright.
- Execute automated test scripts.
- Review test execution results.
- Investigate automation failures.

### Stage 5 – AI-Assisted Testing

- Explore Claude-assisted test script generation.
- Review and validate AI-generated scripts.
- Explore browser interaction using Playwright MCP.
- Compare AI suggestions with QA-defined test scenarios.

## 7. Test Environment

| Component | Details |
|---|---|
| Application | SauceDemo |
| Application Type | Web Application |
| Browser | Chrome |
| Automation Framework | Playwright |
| Code Editor | Visual Studio Code |
| AI Assistant | Claude AI |
| Browser Integration | Playwright MCP |
| Test Data | Public demo credentials |

## 8. Entry Criteria

Testing can begin when:

- The demo application is accessible.
- Application features are available.
- Test scenarios are prepared.
- Required test data is available.
- The test environment is ready.

## 9. Exit Criteria

Testing can be considered complete when:

- All planned test scenarios have been executed.
- Actual and expected results are documented.
- Identified defects are recorded.
- Critical issues are reviewed.
- Test execution results are summarized.
- Available automation scripts are executed and reviewed.

## 10. Defect Management

Any unexpected application behaviour will be documented as a defect.

Each defect report should contain:

- Defect ID
- Defect Title
- Module
- Environment
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Defect Status

## 11. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Demo application unavailable | Retry testing when the application becomes accessible |
| Test data issues | Validate demo credentials before execution |
| Automation script failures | Review locators, waits and execution logs |
| AI-generated incorrect scripts | Perform manual review and validation |
| Browser compatibility issues | Document the browser and environment used |

## 12. Test Deliverables

The following deliverables are planned:

- Test Strategy
- Test Scenarios
- Detailed Test Cases
- Test Execution Report
- Defect Reports
- Playwright Automation Scripts
- AI-Assisted Testing Examples
- MCP Integration Documentation
- Final Test Summary

## 13. Roles and Responsibilities

**QA Engineer:**
- Understand requirements.
- Design and execute test cases.
- Identify and report defects.
- Review automation results.
- Validate AI-generated testing suggestions.

**AI Assistant:**
- Assist with test scenario ideas.
- Support automation script creation.
- Explain and review code.
- Assist with browser exploration.

All AI-generated outputs will be reviewed and validated by the QA engineer.

## 14. Conclusion

This project aims to demonstrate a structured QA approach to testing an e-commerce application while exploring modern automation and AI-assisted testing technologies.

The focus is on combining established software testing practices with Playwright, Claude AI and MCP to understand how these technologies can support effective and reliable software testing.

---

**Prepared by:** Dhanashri Gorle

**Project:** QA Testing Portfolio

**Status:** In Progress
