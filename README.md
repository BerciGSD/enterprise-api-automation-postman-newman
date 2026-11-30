# Enterprise API Test Automation with Postman & Newman

![API Tests](https://github.com/BerciGSD/enterprise-api-automation-postman-newman/actions/workflows/api-tests.yml/badge.svg)

## Architecture
- **Framework**: Postman Collections & Chai.js 5-Layer BDD Assertions
- **Suite Domains**: `01_Smoke_Tests`, `02_Authentication`, `03_User_Management`, `04_E2E_Booking_Flow`, `05_Data_Driven_Runner`
- **Target APIs**: Restful-Booker, Postman Echo, Reqres.in
- **Headless Runner & CI/CD**: Newman CLI + HTML Extra reporting via GitHub Actions (`ubuntu-latest`)

## Local Headless Execution
```bash
newman run QA_Master_Suite.postman_collection.json \
  -e QA_Staging.postman_environment.json \
  --folder 01_Smoke_Tests --folder 02_Authentication --folder 03_User_Management --folder 04_E2E_Booking_Flow \
  -r cli,htmlextra \
  --reporter-htmlextra-export ./reports/newman-report.html
```
