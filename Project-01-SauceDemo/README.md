# SauceDemo Manual Testing Project

## Project Overview
Manual testing project for SauceDemo web application 
(saucedemo.com) — a demo e-commerce platform designed 
for QA practice.

## Tester
Spartak Sahakyan
Junior QA Engineer

## Test Objectives
- Verify core e-commerce functionality including login, 
  product listing, cart, and checkout
- Identify and document defects using professional 
  bug reporting standards
- Validate application behavior across different user types

## Test Environment
- Browser: Firefox
- OS: Windows
- Application URL: https://saucedemo.com
- Test Users: standard_user, problem_user

## Project Structure
- Test-Plan/ — Test plan document outlining scope and approach
- Test-Cases/ — 5 documented test cases with execution results
- Bug-Reports/ — 8 bug reports found during testing of problem_user
- Screenshots/ — 16 screenshots providing visual evidence 
  for all 8 reported bugs

## Summary of Results

### standard_user testing
| Total Test Cases | Passed | Failed |
|---|---|---|
| 5 | 5 | 0 |

### problem_user testing
| Total Bugs Found | Critical | Major | Minor |
|---|---|---|---|
| 8 | 1 | 6 | 1 |

## Bug Reports and Screenshots

| Bug ID | Title | Severity | Screenshots |
|---|---|---|---|
| BUG-001 | All product images display incorrect bulldog image | Major | BUG-001.jpg |
| BUG-002 | Product name and image changes between listing and detail page | Major | BUG-002a-inventory.jpg, BUG-002a-detail.jpg, BUG-002b-inventory.jpg, BUG-002b-detail.jpg, BUG-002c-inventory.jpg, BUG-002c-detail.jpg |
| BUG-003 | Last name field overwrites first name during checkout | Critical | BUG-003a.jpg, BUG-003b.jpg |
| BUG-004 | Sort dropdown does not reorder products for any sort option | Major | BUG-004a.jpg, BUG-004b.jpg |
| BUG-005 | 3 out of 6 products cannot be added to cart | Major | BUG-005.jpg |
| BUG-006 | Remove button on product listing page does not remove items from cart | Major | BUG-006.jpg |
| BUG-007 | Product displays invalid price $√-1 instead of actual price | Major | BUG-007.jpg |
| BUG-008 | About page returns 404 error and does not load | Minor | BUG-008a.jpg, BUG-008b.jpg |

## Key Bugs Found
- BUG-003: Checkout completely broken — last name field 
  overwrites first name, purchase impossible (Critical)
- BUG-005: 3 out of 6 products cannot be added to cart (Major)
- BUG-001: All product images replaced with incorrect 
  bulldog image (Major)
- BUG-007: Product displays invalid price $√-1 (Major)

## Tools Used
- Test Management: Microsoft Excel
- Bug Tracking: Excel (simulating Jira workflow)
- Screenshot Tool: Lightshot
- Browser: Firefox