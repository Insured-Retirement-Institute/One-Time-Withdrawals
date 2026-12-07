
# IRI One-Time-Withdrawals API

## Overview
This repository consolidates three key withdrawal transactions for annuity and retirement products under the **IRI Digital First vision**:

- **Partial Withdrawals**
- **Full Surrender**
- **One-Time RMD (Required Minimum Distribution)**

The initiative modernizes legacy XML/SOAP-based In-Force Transactions (IFT) into RESTful APIs for secure, scalable, and interoperable processing. It leverages industry standards and provides a unified approach for carriers, distributors, and solution providers.

---

## Business Case
### Problem Statement
- Legacy XML/SOAP systems are inefficient, lack modern security, and are nearing end-of-life.
- REST APIs provide real-time, lightweight, and secure data exchange.

### Objectives
- Transition all IFT processing to RESTful API architecture.
- Reduce payload size and processing time.
- Improve integration velocity and security.
- Ensure long-term support and interoperability.

### Key Features
- OpenAPI/Swagger documentation for easy onboarding.
- Accelerated development using validated payload structures.
- Standardized testing framework for early and consistent validation.
- Open contribution to IRI standards for industry-wide adoption.
- OpenAPI 3.1.x specifications with example payloads and conditional validation.
- Data Dictionary for field-level definitions and code lists.

---

## Supported Transactions

### 1. Partial Withdrawals
Handles scenarios where a policyholder withdraws a portion of their funds while keeping the policy active.  
**Folder:** `./partialwithdrawal/`

#### User Stories
- As a Policy Administrator, I want to validate all required fields before submitting a transaction so that I can avoid processing delays.  
- As a System Integrator, I want to map the schema to our internal data model so that we can automate the transaction flow.  
- As a Financial Advisor, I want to confirm the payee’s bank and address details so that I can ensure accurate disbursement.  

#### Personas
**Policy Administrator**  
Goals: Ensure accurate and timely processing of partial withdrawals.  
Needs: Clear schema definitions, validation rules, and integration guidance.  
Pain Points: Manual data entry errors, inconsistent formats, lack of traceability.  

**System Integrator**  
Goals: Implement schema into backend systems and APIs.  
Needs: JSON/XML schema formats, sample payloads, field-level documentation.  
Pain Points: Ambiguous field definitions, missing required attributes.  

**Financial Advisor**  
Goals: Guide clients through partial withdrawal processes.  
Needs: Clear understanding of payment forms, tax implications, and payee details.  
Pain Points: Confusing terminology, paper process.  

---

### 2. Full Surrender
Handles scenarios where a policyholder withdraws the entire balance, effectively terminating the policy.  
**Folder:** `./fullsurrender/`

#### User Stories
- As a Policy Administrator, I want to validate all required fields before submitting a transaction so that I can avoid processing delays.  
- As a System Integrator, I want to map the schema to our internal data model so that we can automate the transaction flow.  
- As a Financial Advisor, I want to confirm the payee’s bank and address details so that I can ensure accurate disbursement.  

#### Personas
**Policy Administrator**  
Goals: Ensure accurate and timely processing of full withdrawals.  
Needs: Clear schema definitions, validation rules, and integration guidance.  
Pain Points: Manual data entry errors, inconsistent formats, lack of traceability.  

**System Integrator**  
Goals: Implement schema into backend systems and APIs.  
Needs: JSON/XML schema formats, sample payloads, field-level documentation.  
Pain Points: Ambiguous field definitions, missing required attributes.  

**Financial Advisor**  
Goals: Guide clients through full withdrawal processes.  
Needs: Clear understanding of payment forms, tax implications, and payee details.  
Pain Points: Confusing terminology, paper process.  

---

### 3. One-Time RMD
Handles scenarios where a policyholder takes a one-time RMD as per regulatory requirements.  
**Folder:** `./onetimermd/`

#### User Stories
- As a Policy Administrator, I want to validate all required fields before submitting a transaction so that I can avoid processing delays.  
- As a System Integrator, I want to map the schema to our internal data model so that we can automate the transaction flow.  
- As a Financial Advisor, I want to confirm the payee’s bank and address details so that I can ensure accurate disbursement.  

#### Personas
**Policy Administrator**  
Goals: Ensure accurate and timely processing of RMD withdrawals.  
Needs: Clear schema definitions, validation rules, and integration guidance.  
Pain Points: Manual data entry errors, inconsistent formats, lack of traceability.  

**System Integrator**  
Goals: Implement schema into backend systems and APIs.  
Needs: JSON/XML schema formats, sample payloads, field-level documentation.  
Pain Points: Ambiguous field definitions, missing required attributes.  

**Financial Advisor**  
Goals: Guide clients through RMD withdrawal processes.  
Needs: Clear understanding of payment forms, tax implications, and payee details.  
Pain Points: Confusing terminology, paper process.  

---

## Schema Overview
Sample of what most schemas includes (one-time-rmd would differ from partial-withdrawal and full-surrender:
- **Root Attributes:**  effectiveDate, isOverride,  nsccParticipantId, allocationOption (for partial withdrawals)
- **Producer Info:** producerNumber, npn, crdNumber.
- **Transaction Amount:** amountType, disbursementType, disbursementPaymentForm.
- **Payee Details:** taxId, paymentForm, bank, address (modeled via payeesOrBeneficiaries[]).
- **Parties:** parties[] including identity, relationships, paymentForm, allocationPercentage, bank, and address information.
- **Fund Distributions:** fundDistributions[] with fundId, fundName, requestedAmount, requestedPercentage, and totalFundValue.
- **Tax Withholding Instructions:** taxWithholdingType, taxRateToUse, taxJurisdiction, filingStatus, percentage/dollar, associated party.
- **Charges:** chargeType, isChargeWaived, chargeWaiverReason.
- **RMD Info:** rmdTaxYear, rmdRequestedAmount, rmdCalculationMethod, rmdPriorYearEndValue, rmdAgeAtDistribution, rmdSpouseDoB.

Detailed schemas for each transaction are available in their respective folders.

---

# Response Schema Overview

All API operations—across synchronous and asynchronous processing models—adhere to a unified **Error schema**. This ensures consistent error handling, predictable integration behavior, and standardized troubleshooting across all transaction types.

## Success Response Expectations

- Return **HTTP 201** created.
- Include a Location header pointing to /v3/policies/{policyNumber}/withdrawal-requests/{requestId}
- Return a 'WithdrawalRequestStatus' object in the response body, including 'requestId', 'status'(CREATED), 'effectiveDate', and 'transactionSubType'
- A GET endpoint is available to retrieve the lifecycle status with **HTTP 200 — SUCCESS**.

---

## Standard Error Schema

Every error response includes:

- An HTTP status code in the **400–599** range
- A structured and validated **error code**
- A **timestamp** indicating when the error occurred
- A developer-focused **technical message** (`message`)
- An optional **userMessage** suitable for display in client applications
- A **correlationId** for cross-system tracing
- Optional **retry guidance** (`isRetryable`)
- A structured collection of **validation errors** (`validationErrors`)

---

# Key Fields

| Field | Description |
|----------|----------|
| **httpStatus** | Numeric HTTP status code (400–599). |
| **code** | Structured machine-readable error identifier in the format `domain.category.subcategory`. |
| **correlationId** | Correlation identifier used for end-to-end request tracing across systems. |
| **message** | Developer-facing explanation of the error intended for troubleshooting and support. |
| **userMessage** | Optional end-user-friendly message suitable for display in portals or consumer-facing applications. |
| **timestamp** | UTC timestamp indicating when the error was detected. |
| **isRetryable** | Indicates whether resubmitting the same request may succeed. |
| **validationErrors** | Optional collection of field-level or business-rule validation failures. |

---

# ValidationError Structure

When validation or business-rule failures occur, the response may include one or more entries in `validationErrors`.

| Field | Description |
|----------|----------|
| **code** | Machine-readable identifier for the specific validation failure. |
| **message** | Developer-facing description of the validation issue. |
| **userMessage** | Optional end-user-friendly validation message. |
| **path** | JSON Pointer identifying the request field associated with the validation issue. |

---

## Purpose & Benefits

This standardized error structure ensures:
- A **predictable experience** across all APIs (synchronous + asynchronous)
- Clear differentiation between **developer diagnostics** and **user‑safe messages**
- Enhanced **traceability** for carriers, distributors, and integrators
- Support for granular **validation feedback** and complex business rule logic
- Easier **monitoring, logging, and cross‑system troubleshooting**

---

# Day‑2 Asynchronous Processing
One‑Time Withdrawal transactions use an asynchronous processing model after initial request submission.
Upon successful validation, the API returns HTTP 201 (Created) and assigns a unique requestId. This response confirms acceptance of the request but does not indicate final transaction completion.
Final processing occurs asynchronously in downstream systems.

## Delivery Model
Day‑2 confirmation events are published to the enterprise event mesh (Advanced Event Mesh).
Consumers receive confirmations through topic‑based subscriptions.
Day‑2 confirmations are event‑driven only.

## Day‑2 Confirmation
Final transaction outcomes are communicated via a Day‑2 withdrawal confirmation event.
The event represents a terminal state of the transaction. Each event includes the original requestId for correlation and traceability. Supported outcomes include:
- SUCCESS
- SUCCESS_WITH_INFO
- FAILURE

## Day‑2 Schema
Day‑2 confirmation events conform to a canonical Day‑2 Withdrawal Confirmation schema.
The schema defines the standardized event structure, including:
- Event metadata (eventId, eventTimestamp, eventType)
- Transaction identifiers (requestId, policyNumber)
- Processing outcome (status, message)
- Execution details (transactionType, transactionSubType, execution date and time)

## Status Visibility
A GET lifecycle endpoint is available to retrieve the current processing status using the requestId.
The GET endpoint provides operational visibility and audit support.
The GET endpoint does not replace Day‑2 event delivery as the source of final confirmation.

---

## OpenAPI Specs
Unified Swagger documentation for all endpoints is available in the `openapi-specs/` folder.

---

## Change Submissions and Reporting Issues

- Issues and bugs can be reported directly within the **Issues** tab of this repository.
- **Security issues** should be reported directly to Katherine Dease at **kdease@irionline.org**.
- Change requests should follow the **standards governance workflow** outlined on the main page.

---

## Code of Conduct

Please review and adhere to the **Code of Conduct** and **Style Guide** provided in the repository to ensure consistency and professionalism.

---

## How to Contribute

- Fork the repo and submit pull requests.
- Report issues via the **Issues** tab.
- Join working groups: **hpikus@irionline.org**.

---

## Business Owners

- **Carrier Business Owner:** digitalfirst@brighthousefinancial.com  
- **Distributor Business Owner:** [contact]  
- **Solution Provider Business Owner:** [contact] 

---

## Versioning ##

## v2.0.0 Highlights
- Follow semantic versioning for spec updates.
- Document changes in commit messages and changelogs to support integrator adoption.

amountType enum extended:
  v1.4.2 → [AMOUNT, PERCENTAGE, MAX, FREEWITHDRAWALAMOUNT, WITHDRAWALUNTILBASIS, EARNINGSONLY]
  v1.5.1 → [AMOUNT, PERCENTAGE, MAX, FREEWITHDRAWALAMOUNT, WITHDRAWALUNTILBASIS, EARNINGSONLY, PENALTYFREE, RIDERFREE]

correlationId, cusip, npn, nsccParticipantId requirement changed:
  v1.4.2 → optional
  v1.5.1 → required

Removed: taxWithholdingInstructions.exemptions
  v1.4.2 → exemptions present
  v1.5.1 → exemptions removed

EVENT MODEL added in v1.5.1: Day2WithdrawalConfirmationEvent
Includes eventType, eventId, eventTimestamp, associatedFirmId, requestId, correlationId, policyNumber, transactionType, transactionSubType, status, message, effectiveDate, npn, nsccParticipantId, transExeDate, and transExeTime.


## v3.0.0 Highlights

- **Error Handling Standardization:** Replaced the error model with the new IRI standardized error structure.
- **Document Processing Support:** Added support for Forms metadata, including the new `forms` array and reusable `Form` schema for attachment-related processing.
- **Allocation Rule Simplification:** Reduced allocation options to `PRORATA`, `SPECIFIED_FUNDS`, and `DEFAULT`.
- **Enum Standardization:** Standardized enum values to consistent `UPPER_SNAKE_CASE` naming conventions.
- **Payment Form Enum Standardization:** Standardized payment method values:DTCC, ACH, EFT, CHECK, WIRE.
- **Documentation Improvements:** Expanded descriptions, examples, validation rules, and business-rule documentation throughout the API.

