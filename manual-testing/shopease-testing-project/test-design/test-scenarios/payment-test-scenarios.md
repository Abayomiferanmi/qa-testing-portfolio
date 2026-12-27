# ShopEase – Payment Test Scenario Register

**Document Version:** 0.1  
**Status:** Draft – Pending Review  
**Testing Type:** Functional Testing  
**Testing Approach:** Black-box, Risk-based

| Scenario ID | Requirement ID | Test Scenario | Classification |
|---|---|---|---|
| TS-PAY-001 | PAY-FR-001 | Verify that ShopEase successfully processes payments through its approved payment provider. | Positive |
| TS-PAY-002 | PAY-FR-001 | Verify that ShopEase handles payment processing failures returned by the payment provider. | Negative |
| TS-PAY-003 | PAY-FR-002 | Verify that ShopEase updates an order's payment status after receiving verified successful payment information. | Positive |
| TS-PAY-004 | PAY-FR-002 | Verify that ShopEase preserves a confirmed payment outcome when an internal processing failure prevents the order's payment status from being updated. | Negative |
| TS-PAY-005 | PAY-FR-003 | Verify that ShopEase correctly distinguishes successful, unsuccessful and pending-verification payment statuses. | Positive |
| TS-PAY-006 | PAY-FR-003 | Verify that ShopEase retains Pending Verification when a payment outcome cannot be reliably established. | Negative |
| TS-PAY-007 | PAY-FR-004 | Verify that repeating a payment request does not result in duplicate charges or payment records. | Negative |
| TS-PAY-008 | PAY-FR-004 | Verify that receiving duplicate payment notifications does not produce duplicate financial effects or payment records. | Negative |
| TS-PAY-009 | PAY-FR-005 | Verify that ShopEase retains Pending Verification when an expected payment notification is delayed or missing. | Negative |
| TS-PAY-010 | PAY-FR-005 | Verify that ShopEase maintains Pending Verification when the payment provider is temporarily unavailable. | Negative |
| TS-PAY-011 | PAY-FR-006 | Verify that ShopEase independently queries the payment provider when an expected notification is not received within the approved verification period. | Positive |
| TS-PAY-012 | PAY-FR-006 | Verify that ShopEase handles provider unavailability during an independent payment verification attempt. | Negative |
| TS-PAY-013 | PAY-FR-007 | Verify that ShopEase identifies discrepancies between payment provider records and internal payment records. | Positive |
| TS-PAY-014 | PAY-FR-007 | Verify that ShopEase reconciles identified payment discrepancies accurately. | Positive |
| TS-PAY-015 | PAY-FR-008 | Verify that customer-facing order and payment statuses reflect verified internal payment records. | Positive |
| TS-PAY-016 | PAY-FR-008 | Verify that ShopEase restores customer-facing payment and order status synchronisation after a temporary communication failure. | Negative |
| TS-PAY-017 | PAY-FR-009 | Verify that ShopEase generates an in-app notification when payment status changes to Successful, Unsuccessful or Pending Verification. | Positive |
| TS-PAY-018 | PAY-FR-009 | Verify that ShopEase sends corresponding email notifications when payment status changes. | Positive |
| TS-PAY-019 | PAY-FR-009 | Verify that email delivery failure does not prevent in-app notification generation or affect payment processing. | Negative |
| TS-PAY-020 | PAY-FR-010 | Verify that customers can access previously received payment notifications from their notification history. | Positive |
| TS-PAY-021 | PAY-FR-010 | Verify that read payment notifications remain accessible in the notification history. | Positive |
| TS-PAY-022 | PAY-FR-011 | Verify that unresolved payment transactions are escalated to the store administrator and customer support team after the approved escalation period. | Positive |
| TS-PAY-023 | PAY-FR-011 | Verify that escalating an unresolved payment does not automatically change its Pending Verification status. | Negative |

## Review Notes

1. All scenarios are proposed and require review against the business requirements.
2. Verification and escalation periods must be defined by the business owner before related test cases are finalised.
3. Test scenarios must be expanded into detailed test cases before execution.
4. Actual results and execution statuses remain Not Executed until testing is performed.
5. The Requirements Traceability Matrix should be updated with these scenario IDs after review.

**Summary:** 11 payment requirements covered by 23 proposed test scenarios.