# Business Requirements Document (BRD) — Billing Application

## 1. Document purpose
Demonstrate how a Business Analyst can elicit stakeholder needs, document billing functionality, model workflows, coordinate with development, and validate billing calculations.

## 2. Business problem / opportunity
The business needs a consistent, documented workflow for the capabilities in scope. The current-state process, pain points, baseline performance and quantified business impact were not provided; these must be established during stakeholder discovery.

## 3. Business objectives
- Document stakeholder needs and expected outcomes.
- Define a shared scope for business and delivery teams.
- Reduce avoidable process errors through clear requirements and validation.
- Provide testable outcomes for UAT.

## 4. Stakeholders and users
- Billing operator
- Customer
- Business stakeholder
- Development team
- QA/UAT representative

## 5. In-scope capabilities
- Capture customer and transaction details
- Select billable products or services and quantities
- Calculate line amounts, subtotal, applicable taxes/charges and final total
- Review and confirm a bill
- Generate or display a bill summary
- Handle invalid or incomplete billing inputs

## 6. Out of scope / not yet confirmed
- Specific vendor products, infrastructure and integrations.
- Detailed regulatory, legal, tax or payment rules unless confirmed by stakeholders.
- Production deployment, operational support and service-level commitments.

## 7. High-level business requirements
- **BR-01:** The solution shall support capture customer and transaction details.
- **BR-02:** The solution shall support select billable products or services and quantities.
- **BR-03:** The solution shall support calculate line amounts, subtotal, applicable taxes/charges and final total.
- **BR-04:** The solution shall support review and confirm a bill.
- **BR-05:** The solution shall support generate or display a bill summary.
- **BR-06:** The solution shall support handle invalid or incomplete billing inputs.

## 8. Success measures (to be agreed)
- Requirement coverage and stakeholder sign-off.
- UAT pass rate and number/severity of open defects.
- Process accuracy and completion time, measured against an agreed baseline.

## 9. Risks
- Incorrect calculation rules may produce inaccurate bills
- Unclear rounding or tax rules may cause discrepancies
- Incomplete input validation may allow invalid bills
- Changes to billing rules may not be communicated to all stakeholders

## 10. Source alignment and limitations
The resume describes stakeholder requirement gathering, BRD/FRD preparation, use case diagrams, development-team coordination, test execution and billing-calculation validation. Exact tax rules, payment methods, user roles and integrations were not specified; confirm these with stakeholders before treating them as final requirements.

## 11. Approval
| Role | Name | Approval date | Status |
|---|---|---|---|
| Business owner | TBD | TBD | Pending |
| Product / process owner | TBD | TBD | Pending |
| Business Analyst | Portfolio author | TBD | Draft |
