# Enterprise API Test Automation with Postman & Newman

![API Tests](https://github.com/BerciGSD/enterprise-api-automation-postman-newman/actions/workflows/api-tests.yml/badge.svg)

## System Architecture Diagram

```mermaid
flowchart TD
    subgraph Suite["QA_Automation_Master_Suite (24 Requests)"]
        F1["01_Smoke_Tests (5)"]
        F2["02_Authentication (1)"]
        F3["03_User_Management (7)"]
        F4["04_E2E_Booking_Flow (8)"]
        F5["05_Data_Driven_Runner (3)"]
    end

    ENV[("QA-Staging Environment Vault\n{{baseUrl}}, {{authToken}}, {{bookingId}}")]
    DDT[("Data-Driven Fixtures\nbooking-data.json")]

    F2 -->|"Extracts {{authToken}}"| ENV
    ENV -->|"Injects Cookie & {{bookingId}}"| F4
    F4 -->|"Teardown unsets {{bookingId}}"| ENV
    DDT -->|"pm.iterationData.get()"| F5

    Suite --> NEWMAN["Newman CLI + HTML Extra Reporter"]
    ENV --> NEWMAN
    NEWMAN --> GHA["GitHub Actions (ubuntu-latest)"]
    GHA --> ARTIFACT["HTML Test Report Artifact & CI Badge"]
```

## Technical Architecture Narrative

This automation suite follows a single cumulative collection pattern (`QA_Automation_Master_Suite`) organized across five numerically prefixed domains (`01_Smoke_Tests` through `05_Data_Driven_Runner`) to guarantee deterministic execution order. All host URLs, session tokens, and transient resource identifiers are decoupled into an external environment vault (`QA-Staging`) to enforce strict Zero-Hardcoding portability across staging and production tiers, while `02_Authentication` and `04_E2E_Booking_Flow` dynamically propagate `{{authToken}}` and `{{bookingId}}` before purging transient state during teardown to prevent cross-run test bleed.

Every endpoint enforces 5-layer Chai.js BDD validation—verifying HTTP status codes, sub-500ms latency SLAs, `Content-Type` headers, JSON data types/schemas, and business payload integrity—alongside boundary testing powered by external JSON/CSV datasets via `pm.iterationData`. In continuous integration, GitHub Actions runs Newman CLI headlessly on `ubuntu-latest` with fail-fast exit-code gating and `if: always()` HTML Extra artifact archival so stakeholders can inspect full request/response telemetry on every commit.

## Local Headless Execution

```bash
newman run QA_Master_Suite.postman_collection.json \
  -e QA_Staging.postman_environment.json \
  --folder 01_Smoke_Tests --folder 02_Authentication --folder 03_User_Management --folder 04_E2E_Booking_Flow \
  -r cli,htmlextra \
  --reporter-htmlextra-export ./reports/newman-report.html
```
