# Test Cases and UAT — Billing Application

| ID | Scenario | Test data / steps | Expected result | Type |
|---|---|---|---|---|
| BILL-TC-01 | Calculate a bill with valid items and quantities | Enter valid item descriptions, rates and quantities | Line amounts and final total match the approved calculation rule | Positive |
| BILL-TC-02 | Validate missing required input | Leave a required item field blank and calculate | A clear validation message is displayed and invalid calculation is prevented | Negative |
| BILL-TC-03 | Check quantity boundary | Enter zero or a negative quantity | The application rejects the value or applies the agreed business rule | Boundary |
| BILL-TC-04 | Verify rounding | Enter values that require decimal rounding | Displayed amounts follow the agreed rounding convention | Boundary |
| BILL-TC-05 | Review bill summary | Calculate a valid bill and open its summary | Items, quantities, rates and totals are displayed consistently | UAT |

## UAT approach
1. Confirm business-approved scope, test data and entry criteria.
2. Have business users execute the scenarios in a representative test environment.
3. Record actual result, Pass/Fail, evidence, defect ID, severity and tester.
4. Retest fixes and record regression results.
5. Obtain business-owner sign-off or document accepted outstanding issues.

## UAT execution log (template)
| Test case ID | Tester | Actual result | Pass/Fail | Evidence / defect ID | Date |
|---|---|---|---|---|---|
| TBD | TBD | TBD | Not run | TBD | TBD |

**Note:** Expected results that depend on unconfirmed business rules must be agreed before execution.
