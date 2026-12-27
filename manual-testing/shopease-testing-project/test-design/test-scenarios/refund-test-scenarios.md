# ShopEase – Refund and Replacement Test Scenario Register

**Document Version:** 0.1  
**Status:** Draft – Pending Review  
**Testing Type:** Functional Testing  
**Testing Approach:** Black-box, Risk-based

| Scenario ID | Requirement ID | Test Scenario | Classification |
|---|---|---|---|
| TS-REF-001 | REF-FR-001 | Verify that customers can request cancellation and a refund for paid orders that have not been shipped. | Positive |
| TS-REF-002 | REF-FR-001 | Verify that customers cannot request cancellation and a refund through this process for orders that have already been shipped. | Negative |
| TS-REF-003 | REF-FR-002 | Verify that customers can submit return or refund requests for delivered products that meet the approved return policy. | Positive |
| TS-REF-004 | REF-FR-002 | Verify that ShopEase rejects return or refund requests that do not meet the approved return policy. | Negative |
| TS-REF-005 | REF-FR-003 | Verify that ShopEase requires customers to receive shipped products before initiating a return or refund request. | Negative |
| TS-REF-006 | REF-FR-004 | Verify that ShopEase requires customers to provide a reason when submitting cancellation or refund requests. | Negative |
| TS-REF-007 | REF-FR-005 | Verify that customers can upload supporting evidence when submitting a return or refund request. | Positive |
| TS-REF-008 | REF-FR-005 | Verify that ShopEase requires supporting evidence for defective or incorrect product claims. | Negative |
| TS-REF-009 | REF-FR-005 | Verify that ShopEase allows change-of-mind requests without mandatory supporting evidence, subject to the approved policy. | Positive |
| TS-REF-010 | REF-FR-006 | Verify that customers can select an approved return method when submitting a return request. | Positive |
| TS-REF-011 | REF-FR-006 | Verify that ShopEase prevents customers from selecting an unapproved return method. | Negative |
| TS-REF-012 | REF-FR-007 | Verify that ShopEase acknowledges submitted return and refund requests. | Positive |
| TS-REF-013 | REF-FR-007 | Verify that customers can track return, inspection and refund progress, including relevant dates, statuses and estimated completion timelines. | Positive |
| TS-REF-014 | REF-FR-008 | Verify that returned products are inspected and refund eligibility is determined according to the approved policy. | Positive |
| TS-REF-015 | REF-FR-009 | Verify that customers can choose between an eligible replacement and refund when both options are available. | Positive |
| TS-REF-016 | REF-FR-010 | Verify that ShopEase checks replacement product availability before confirming a replacement request. | Positive |
| TS-REF-017 | REF-FR-011 | Verify that ShopEase offers a refund when the requested replacement product is unavailable. | Positive |
| TS-REF-018 | REF-FR-012 | Verify that customers receive a notification when their replacement requests are approved. | Positive |
| TS-REF-019 | REF-FR-013 | Verify that ShopEase creates a replacement order after an eligible replacement request is approved. | Positive |
| TS-REF-020 | REF-FR-013 | Verify that customers can track approved replacement orders through fulfilment and delivery. | Positive |
| TS-REF-021 | REF-FR-014 | Verify that ShopEase communicates the estimated refund completion timeframe after an approved refund is initiated. | Positive |
| TS-REF-022 | REF-FR-015 | Verify that customers receive notifications whenever their refund status changes, including approval, processing and completion. | Positive |
| TS-REF-023 | REF-FR-016 | Verify that ShopEase retains a refund as Pending when the payment provider fails to confirm successful processing. | Negative |
| TS-REF-024 | REF-FR-016 | Verify that ShopEase alerts the store administrator when a refund remains pending because provider confirmation is unavailable. | Positive |
| TS-REF-025 | REF-FR-017 | Verify that ShopEase automatically retries pending refunds when the payment provider becomes available. | Positive |
| TS-REF-026 | REF-FR-017 | Verify that automatic refund retries do not create duplicate refund transactions. | Negative |
| TS-REF-027 | REF-FR-018 | Verify that ShopEase prevents duplicate refund requests for the same order while an existing request is being processed. | Negative |
| TS-REF-028 | REF-FR-019 | Verify that customers can access their previous refund and replacement request history, including statuses and dates. | Positive |
| TS-REF-029 | REF-FR-020 | Verify that ShopEase calculates eligible refunds using the amount paid for the returned product, excluding delivery charges. | Positive |
| TS-REF-030 | REF-FR-021 | Verify that customers receive refund confirmation and a transaction reference after successful provider processing. | Positive |
| TS-REF-031 | REF-FR-022 | Verify that ShopEase independently verifies refund status with the provider when expected confirmation is missing. | Positive |
| TS-REF-032 | REF-FR-022 | Verify that ShopEase does not initiate another refund before checking the provider's status when confirmation is missing. | Negative |
| TS-REF-033 | REF-FR-023 | Verify that ShopEase automatically escalates refunds that remain pending beyond the approved processing timeframe. | Positive |

## Review Notes

1. Return windows, eligibility conditions and refund timelines must follow the approved business policy.
2. Refund calculations must exclude delivery charges, as specified in the business requirements.
3. Automatic retries must not produce duplicate financial transactions.
4. Missing refund confirmation must trigger provider verification before another refund is attempted.
5. All scenarios are drafts and have not been executed.

**Summary:** 23 refund requirements covered by 33 proposed test scenarios.