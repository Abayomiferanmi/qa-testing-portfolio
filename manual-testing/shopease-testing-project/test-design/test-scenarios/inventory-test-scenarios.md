# ShopEase – Inventory Test Scenario Register

**Document Version:** 0.1  
**Status:** Draft – Pending Review  
**Testing Type:** Functional Testing  
**Testing Approach:** Black-box, Risk-based

| Scenario ID | Requirement ID | Test Scenario | Classification |
|---|---|---|---|
| TS-INV-001 | INV-FR-001 | Verify that ShopEase displays the correct product availability to customers. | Positive |
| TS-INV-002 | INV-FR-001 | Verify that ShopEase updates displayed product availability when inventory changes. | Positive |
| TS-INV-003 | INV-FR-002 | Verify that ShopEase prevents customers from purchasing quantities exceeding available inventory. | Negative |
| TS-INV-004 | INV-FR-002 | Verify that ShopEase allocates available stock accurately when multiple customers attempt to reserve stock simultaneously. | Positive |
| TS-INV-005 | INV-FR-003 | Verify that ShopEase temporarily reserves inventory during checkout. | Positive |
| TS-INV-006 | INV-FR-003 | Verify that ShopEase protects reserved stock while payment remains unresolved and the reservation is valid. | Positive |
| TS-INV-007 | INV-FR-003 | Verify that ShopEase releases reserved stock after payment failure is confirmed. | Positive |
| TS-INV-008 | INV-FR-003 | Verify that ShopEase automatically releases expired inventory reservations. | Positive |
| TS-INV-009 | INV-FR-004 | Verify that ShopEase notifies customers when their requested quantity exceeds available stock. | Positive |
| TS-INV-010 | INV-FR-004 | Verify that customers can accept the available quantity when their requested quantity exceeds available stock. | Positive |
| TS-INV-011 | INV-FR-004 | Verify that customers can cancel their request when their requested quantity exceeds available stock. | Positive |
| TS-INV-012 | INV-FR-005 | Verify that ShopEase handles successful payment confirmation received after the associated inventory reservation has expired without creating duplicate inventory allocations or conflicting fulfilment commitments. | Positive |

## Review Notes

1. Simultaneous inventory allocation should be tested using multiple customer sessions.
2. Reservation expiry must be based on the approved reservation period.
3. Payment confirmation after reservation expiry must be tested against the approved fulfilment and refund policy.
4. All scenarios are drafts and have not been executed.

**Summary:** 5 inventory requirements covered by 12 proposed test scenarios.