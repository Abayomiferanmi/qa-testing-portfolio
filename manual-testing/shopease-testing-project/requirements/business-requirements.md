

# ShopEase – Business Requirements Register

**Version:** 0.2  
**Status:** Draft – Pending Review and Approval  
**Project:** ShopEase E-commerce System

## 1. Payment Requirements

|ID | Requirement |
|---|---|
| PAY-FR-001 | ShopEase must support payment processing through its approved payment provider. |
| PAY-FR-002 | ShopEase must update an order's payment status based on verified payment information and preserve confirmed payment outcomes when temporary internal processing failures prevent the update. |
| PAY-FR-003 | ShopEase must distinguish successful, unsuccessful and pending-verification payment statuses. Outcomes that cannot yet be reliably established must remain pending verification until confirmation is obtained. |
| PAY-FR-004 | ShopEase must ensure repeated payment requests and duplicate payment notifications relating to the same transaction do not result in duplicate charges, payment records or other repeated financial effects. |
| PAY-FR-005 | ShopEase must safely handle delayed or missing payment notifications by retaining the payment status as Pending Verification until the provider's status can be reliably established, including when the provider is temporarily unavailable. |
| PAY-FR-006 | ShopEase must independently query the payment provider when an expected payment notification has not been received within the verification period approved by the business owner. |
| PAY-FR-007 | ShopEase must identify and reconcile discrepancies between the payment provider's confirmed status and its own payment records. |
| PAY-FR-008 | ShopEase must ensure customer-facing order and payment statuses are synchronised with verified internal payment records, including recovery from temporary communication failures. |
| PAY-FR-009 | ShopEase must automatically generate in-app notifications when a customer's payment status changes to successful, unsuccessful or pending verification. Corresponding email notifications must be sent as a complementary communication channel. Email delivery failure must not prevent in-app notification generation or affect payment processing. |
| PAY-FR-010 | ShopEase must retain customers' in-app payment notifications in a notification history section, allowing customers to access previously received notifications, including those already read. |
| PAY-FR-011 | ShopEase must escalate payment transactions that remain unresolved beyond the approved escalation period to the store administrator and customer support team for investigation. |

## 2. Inventory Requirements

| ID | Requirement |
|---|---|
| INV-FR-001 | ShopEase must display product availability to customers. |
| INV-FR-002 | ShopEase must prevent customers from reserving or purchasing quantities exceeding available inventory and ensure accurate allocation when multiple customers attempt to reserve stock simultaneously. |
| INV-FR-003 | ShopEase must temporarily reserve inventory during checkout, protect the reserved quantity while its associated payment remains unresolved and the reservation remains valid under the approved reservation policy, release the reservation when payment is confirmed unsuccessful, and automatically release expired reservations in accordance with the approved reservation period. |
| INV-FR-004 | ShopEase must notify customers when their requested quantity exceeds available inventory and allow them to accept the available quantity or cancel their request. |
| INV-FR-005 | ShopEase must handle successful payment confirmations received after an associated inventory reservation has expired without creating duplicate inventory allocations or conflicting fulfilment commitments. |

## 3. Refund and Replacement Requirements

| ID | Requirement |
|---|---|
| REF-FR-001 | ShopEase must allow customers to request cancellation and a refund for paid orders that have not yet been shipped. |
| REF-FR-002 | ShopEase must allow customers to submit return or refund requests for delivered products, subject to the approved return and refund policy. |
| REF-FR-003 | ShopEase must require customers to receive shipped products before initiating a return or refund request. |
| REF-FR-004 | ShopEase must require customers to provide a reason when submitting an order cancellation or refund request. |
| REF-FR-005 | ShopEase must allow customers to upload supporting evidence showing the product's condition when submitting a return or refund request. Evidence must be mandatory for defective or incorrect product claims and optional for change-of-mind requests, subject to approved policy. |
| REF-FR-006 | ShopEase must provide approved return methods and require customers to use one when returning products. |
| REF-FR-007 | ShopEase must acknowledge return/refund requests and allow customers to track the return, inspection and refund process, including relevant dates, status updates and estimated refund completion timelines. |
| REF-FR-008 | ShopEase must inspect returned products and determine refund eligibility according to the approved return and refund policy before processing a refund. |
| REF-FR-009 | ShopEase must allow customers to choose between an eligible replacement and a refund when both options are available. |
| REF-FR-010 | ShopEase must verify availability of the requested replacement product before confirming a replacement. |
| REF-FR-011 | ShopEase must offer customers a refund when the requested replacement product is unavailable, subject to approved policy. |
| REF-FR-012 | ShopEase must notify customers when their replacement requests are approved. |
| REF-FR-013 | ShopEase must create a replacement order for approved replacement requests and allow the replacement to be tracked through fulfilment and delivery. |
| REF-FR-014 | ShopEase must communicate the estimated refund completion timeframe to customers once an approved refund has been initiated, taking into account the payment provider's processing time. |
| REF-FR-015 | ShopEase must notify customers whenever refund status changes, including approval, processing and completion. |
| REF-FR-016 | ShopEase must retain refunds as Pending when the payment provider fails to confirm successful processing and alert the store administrator for investigation. |
| REF-FR-017 | ShopEase must automatically retry pending refunds when the provider becomes available, while preventing duplicate refund transactions. |
| REF-FR-018 | ShopEase must prevent duplicate refund requests for the same order while an existing request is being processed. |
| REF-FR-019 | ShopEase must maintain refund/replacement request history, allowing customers to view previous requests, statuses and dates from their accounts. |
| REF-FR-020 | ShopEase must refund the eligible amount paid for a returned product, excluding delivery charges, in accordance with the approved refund policy. |
| REF-FR-021 | ShopEase must provide customers with refund confirmation and a transaction reference once the provider successfully processes the refund. |
| REF-FR-022 | ShopEase must independently verify refund status with the provider when expected confirmation is missing before attempting to process the refund again. |
| REF-FR-023 | ShopEase must automatically escalate refunds pending beyond the approved processing timeframe to the store administrator for investigation. |

## 4. Security Requirements

| ID | Requirement |
|---|---|
| SEC-FR-001 | Customers can only access refund requests belonging to their accounts. |
| SEC-FR-002 | Only authorised personnel can approve refunds. |
| SEC-FR-003 | Only authorised personnel can manually process refunds. |
| SEC-FR-004 | ShopEase must maintain records of important refund activities for accountability. |

## 5. Outstanding Business Decisions

The following details still require business-owner validation:

- Approved refund and return eligibility period.
- Inventory reservation duration.
- Payment verification and escalation periods.
- Refund processing and escalation timeframes.
- Specific exceptions and conditions under the refund policy.

