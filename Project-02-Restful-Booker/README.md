# Restful-Booker API Testing Project

## Project Overview
API testing project for the Restful-Booker hotel booking API.
Tests cover full CRUD lifecycle, authentication, and negative
test scenarios using Postman.

## Tester
Spartak Sahakyan
Junior QA Engineer

## Test Objectives
- Verify all core API endpoints function correctly
- Validate authentication and token-based security
- Test negative scenarios including missing data and 
  unauthorized requests
- Document real API bugs discovered during testing

## Test Environment
- Tool: Postman
- API Base URL: https://restful-booker.herokuapp.com
- Documentation: https://restful-booker.herokuapp.com/apidoc
- OS: Windows

## Project Structure
- Postman-Collection/ — Exported Postman collection with 
  all requests, assertions, and descriptions
- Screenshots/ — Visual evidence of test execution and results
- Test-Report/ — Test execution summary

## Test Summary

| Total Requests | Positive Tests | Negative Tests | Total Assertions |
|---|---|---|---|
| 9 | 6 | 3 | 29 |

## Requests and Results

| # | Request | Type | Assertions | Result |
|---|---|---|---|---|
| 1 | GET All Bookings | Positive | 3 | Pass |
| 2 | GET Single Booking | Positive | 5 | Pass |
| 3 | POST Create Token | Positive | 4 | Pass |
| 4 | POST Create Booking | Positive | 5 | Pass |
| 5 | PUT Update Booking | Positive | 4 | Pass |
| 6 | DELETE Booking | Positive | 2 | Pass |
| 7 | GET Non-Existent Booking | Negative | 2 | Pass |
| 8 | POST Create Booking Missing Data | Negative | 2 | Pass |
| 9 | DELETE Booking Without Token | Negative | 2 | Pass |

## Bug Found During Testing

### BUG-001 — Server returns 500 for missing required fields
- Endpoint: POST /booking
- Severity: Major
- Expected: 400 Bad Request when required fields are missing
- Actual: 500 Internal Server Error — server crashes on 
  incomplete input
- Impact: API does not handle invalid user input gracefully

## Screenshots

| File | Description |
|---|---|
| Collection-Overview.jpg | Full collection showing all 9 requests |
| Positive-Tests-Passing.jpg | POST Create Booking with all 5 assertions passing |
| Negative-500-Bug.jpg | Missing data test showing 500 bug |
| Negative-403-Unauthorized.jpg | Unauthorized delete correctly rejected |
| Collection-Variables.jpg | Token and bookingid saved automatically |

## Key Concepts Demonstrated
- REST API methods — GET, POST, PUT, DELETE
- Token-based authentication
- Positive and negative test scenarios
- Automated assertions using Postman test scripts
- Collection variables for dynamic data (token, bookingid)
- Bug identification and documentation

## Tools Used
- API Testing: Postman
- Collection Export: Postman v2.1 JSON
- Screenshot Tool: Lightshot
- Version Control: Git and GitHub