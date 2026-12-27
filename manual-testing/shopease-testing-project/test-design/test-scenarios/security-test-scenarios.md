# ShopEase – Security Test Scenario Register

**Document Version:** 0.1  
**Status:** Draft – Pending Review  
**Testing Type:** Security Testing  
**Testing Approach:** Black-box

| Scenario ID | Requirement ID | Test Scenario | Classification |
|---|---|---|---|
| TS-SEC-001 | SEC-FR-001 | Verify that customers can access their own refund requests. | Positive |
| TS-SEC-002 | SEC-FR-001 | Verify that customers cannot access refund requests belonging to other customers. | Negative |
| TS-SEC-003 | SEC-FR-002 | Verify that authorised personnel can approve refund requests. | Positive |
| TS-SEC-004 | SEC-FR-002 | Verify that unauthorised personnel cannot approve refund requests. | Negative |
| TS-SEC-005 | SEC-FR-003 | Verify that authorised personnel can manually process refunds. | Positive |
| TS-SEC-006 | SEC-FR-003 | Verify that unauthorised personnel cannot manually process refunds. | Negative |
| TS-SEC-007 | SEC-FR-004 | Verify that ShopEase records important refund activities for accountability. | Positive |
| TS-SEC-008 | SEC-FR-004 | Verify that recorded refund activity contains sufficient information to identify the action, responsible user and relevant transaction. | Positive |

## Review Notes

1. Customer access restrictions should be tested using separate customer accounts.
2. Authorisation tests should cover users with different assigned roles and permissions.
3. Refund activity records should be checked for completeness and accuracy.
4. All scenarios are drafts and have not been executed.

**Summary:** 4 security requirements covered by 8 proposed test scenarios.