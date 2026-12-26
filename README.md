# QA Portfolio: Saucedemo Testing

A learning project where I practise manual and automated software testing on the demo shopping website https://www.saucedemo.com.

## What is in this project

- Manual testing: 20 test cases (login, cart, checkout, logout) and 7 bug reports, written in a spreadsheet with steps, expected result, actual result, status and severity.
- Automated testing with Playwright and JavaScript:
  - `tests/saucedemo-login.spec.js`: TC-001 to TC-005 (valid login, invalid password, empty username, empty password, locked out user)
  - `tests/saucedemo-cart.spec.js`: TC-011 to TC-013 (add one product, add more products, remove a product)

## How to run the tests

1. Install Node.js (LTS version)
2. Run `npm install`
3. Run `npx playwright install`
4. Run `npx playwright test --project=chromium`

## Tools used

Playwright, JavaScript, Node.js, GitHub, GitHub Codespaces, spreadsheet for test cases and bug reports.

## About this project

I am learning software testing. I built this project step by step with the help of an AI assistant while learning test cases, bug reports and test automation.

## Documents

- [Manual test cases](TEST_CASES.md)
- [Bug reports](BUG_REPORTS.md)
