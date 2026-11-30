# User Stories and Acceptance Criteria — Billing Application

## US-01
As a billing operator, I want to enter billable items and quantities so that I can prepare a bill.

**Acceptance criteria**
- Given valid bill inputs, when the bill is calculated, then line amounts and totals follow the approved calculation rules.

## US-02
As a billing operator, I want the application to calculate totals consistently so that manual calculation errors are reduced.

**Acceptance criteria**
- Given a required field is missing, when the user attempts to calculate the bill, then the application identifies the missing information.

## US-03
As a customer, I want to review an itemised bill so that I can understand the charges.

**Acceptance criteria**
- Given a bill has been calculated, when the operator reviews it, then the bill summary displays the entered items and calculated totals.

## US-04
As a business stakeholder, I want billing rules to be documented so that changes can be assessed consistently.

## Definition of Ready (suggested)
- Story has a clear user/value statement.
- Dependencies and business rules are identified.
- Acceptance criteria are testable and reviewed.
- Open questions are recorded.

## Definition of Done (suggested)
- Acceptance criteria are met.
- Relevant tests are completed and results recorded.
- Business/UAT feedback is addressed or documented.
