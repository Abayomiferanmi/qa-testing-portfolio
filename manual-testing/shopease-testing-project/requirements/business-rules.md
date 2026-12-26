

# ShopEase – Business Rules Register

**Version:** 0.1  
**Status:** Draft – Pending Review and Approval

| Rule ID | Business Rule | Related Requirements |
|---|---|---|
| BR-001 | Inventory must be allocated according to the reservation policy approved by the business owner. | INV-FR-002, INV-FR-003 |
| BR-002 | ShopEase must obtain the customer's confirmation before reserving a reduced quantity when the requested quantity exceeds available stock. | INV-FR-004 |
| BR-003 | When a payment is confirmed successful after its associated inventory reservation has expired, ShopEase must reconcile the payment and inventory records without creating duplicate inventory allocation. Fulfilment or refund must follow the approved business policy. | INV-FR-005 |
| BR-004 | Escalating an unresolved payment for administrative investigation must not automatically change its payment status. The status must remain Pending Verification until its outcome is reliably established. | PAY-FR-003, PAY-FR-011 |

## Pending Business Validation

The following decisions must be confirmed before these rules can be treated as approved:

- The exact inventory reservation period.
- The procedure for handling successful payments received after reservation expiry.
- The payment verification and escalation periods.

