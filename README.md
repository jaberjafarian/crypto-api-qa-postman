# Crypto API QA Automation (Postman)

## Overview
This repository contains an automated API testing project built with Postman
for validating cryptocurrency price and market data APIs.

## Tech Stack
- Postman (Collections, Pre-request Scripts, Tests)
- JavaScript
- Git & GitHub

## Test Architecture
- Folder-level tests (common assertions)
- Request-level tests (business logic)
- Chained requests using Collection Variables

## Covered Scenarios
- Positive price validation
- Dynamic coin list handling
- Currency validation
- Negative scenarios (invalid params)


## How to Run
1. Import the Postman collection
2. Run the collection using Collection Runner
3. Review test results

## Notes
- Collection variables are used for chaining and state management
- No secrets or API keys are stored in the repository