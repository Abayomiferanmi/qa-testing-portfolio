# ShopEase – Requirements Traceability Matrix (RTM)

**Version:** 0.2  
**Status:** Draft – Pending Review  
**Project:** ShopEase E-commerce Application  
**Phase:** 3 – Test Design

## 1. Purpose

This matrix links each business requirement to its applicable business rule and test scenarios. Test case IDs and execution results will be added as the project progresses.

## 2. Traceability Matrix

### Payment Requirements

| Requirement ID | Business Rule ID | Test Scenario ID(s) | Test Case ID(s) | Execution Status |
|---|---|---|---|---|
| PAY-FR-001 | — | TS-PAY-001, TS-PAY-002 | Pending | Not Executed |
| PAY-FR-002 | — | TS-PAY-003, TS-PAY-004 | Pending | Not Executed |
| PAY-FR-003 | BR-004 | TS-PAY-005, TS-PAY-006 | Pending | Not Executed |
| PAY-FR-004 | — | TS-PAY-007, TS-PAY-008 | Pending | Not Executed |
| PAY-FR-005 | BR-004 | TS-PAY-009, TS-PAY-010 | Pending | Not Executed |
| PAY-FR-006 | — | TS-PAY-011, TS-PAY-012 | Pending | Not Executed |
| PAY-FR-007 | — | TS-PAY-013, TS-PAY-014 | Pending | Not Executed |
| PAY-FR-008 | — | TS-PAY-015, TS-PAY-016 | Pending | Not Executed |
| PAY-FR-009 | — | TS-PAY-017, TS-PAY-018, TS-PAY-019 | Pending | Not Executed |
| PAY-FR-010 | — | TS-PAY-020, TS-PAY-021 | Pending | Not Executed |
| PAY-FR-011 | BR-004 | TS-PAY-022, TS-PAY-023 | Pending | Not Executed |

### Inventory Requirements

| Requirement ID | Business Rule ID | Test Scenario ID(s) | Test Case ID(s) | Execution Status |
|---|---|---|---|---|
| INV-FR-001 | — | TS-INV-001, TS-INV-002 | Pending | Not Executed |
| INV-FR-002 | BR-001 | TS-INV-003, TS-INV-004 | Pending | Not Executed |
| INV-FR-003 | BR-001 | TS-INV-005, TS-INV-006, TS-INV-007, TS-INV-008 | Pending | Not Executed |
| INV-FR-004 | BR-002 | TS-INV-009, TS-INV-010, TS-INV-011 | Pending | Not Executed |
| INV-FR-005 | BR-003 | TS-INV-012 | Pending | Not Executed |

### Refund and Replacement Requirements

| Requirement ID | Business Rule ID | Test Scenario ID(s) | Test Case ID(s) | Execution Status |
|---|---|---|---|---|
| REF-FR-001 | — | TS-REF-001, TS-REF-002 | Pending | Not Executed |
| REF-FR-002 | — | TS-REF-003, TS-REF-004 | Pending | Not Executed |
| REF-FR-003 | — | TS-REF-005 | Pending | Not Executed |
| REF-FR-004 | — | TS-REF-006 | Pending | Not Executed |
| REF-FR-005 | — | TS-REF-007, TS-REF-008, TS-REF-009 | Pending | Not Executed |
| REF-FR-006 | — | TS-REF-010, TS-REF-011 | Pending | Not Executed |
| REF-FR-007 | — | TS-REF-012, TS-REF-013 | Pending | Not Executed |
| REF-FR-008 | — | TS-REF-014 | Pending | Not Executed |
| REF-FR-009 | — | TS-REF-015 | Pending | Not Executed |
| REF-FR-010 | — | TS-REF-016 | Pending | Not Executed |
| REF-FR-011 | — | TS-REF-017 | Pending | Not Executed |
| REF-FR-012 | — | TS-REF-018 | Pending | Not Executed |
| REF-FR-013 | — | TS-REF-019, TS-REF-020 | Pending | Not Executed |
| REF-FR-014 | — | TS-REF-021 | Pending | Not Executed |
| REF-FR-015 | — | TS-REF-022 | Pending | Not Executed |
| REF-FR-016 | — | TS-REF-023, TS-REF-024 | Pending | Not Executed |
| REF-FR-017 | — | TS-REF-025, TS-REF-026 | Pending | Not Executed |
| REF-FR-018 | — | TS-REF-027 | Pending | Not Executed |
| REF-FR-019 | — | TS-REF-028 | Pending | Not Executed |
| REF-FR-020 | — | TS-REF-029 | Pending | Not Executed |
| REF-FR-021 | — | TS-REF-030 | Pending | Not Executed |
| REF-FR-022 | — | TS-REF-031, TS-REF-032 | Pending | Not Executed |
| REF-FR-023 | — | TS-REF-033 | Pending | Not Executed |

### Security Requirements

| Requirement ID | Business Rule ID | Test Scenario ID(s) | Test Case ID(s) | Execution Status |
|---|---|---|---|---|
| SEC-FR-001 | — | TS-SEC-001, TS-SEC-002 | Pending | Not Executed |
| SEC-FR-002 | — | TS-SEC-003, TS-SEC-004 | Pending | Not Executed |
| SEC-FR-003 | — | TS-SEC-005, TS-SEC-006 | Pending | Not Executed |
| SEC-FR-004 | — | TS-SEC-007, TS-SEC-008 | Pending | Not Executed |

## 3. Business Rule Traceability

| Business Rule ID | Linked Requirement IDs |
|---|---|
| BR-001 | INV-FR-002, INV-FR-003 |
| BR-002 | INV-FR-004 |
| BR-003 | INV-FR-005 |
| BR-004 | PAY-FR-003, PAY-FR-005, PAY-FR-011 |

## 4. Traceability Summary

| Category | Requirements | Test Scenarios |
|---|---:|---:|
| Payment | 11 | 23 |
| Inventory | 5 | 12 |
| Refund and Replacement | 23 | 33 |
| Security | 4 | 8 |
| **Total** | **43** | **76** |

## 5. Current Status

- All 43 requirements have proposed test scenario mappings.
- All 4 business rules have been linked to their relevant requirements.
- Test case IDs remain Pending until detailed test cases are designed.
- Execution status remains Not Executed because no application testing has taken place.

**Next update:** Populate the Test Case ID column as test cases are created, then update execution status during Phase 4 – Test Execution.

