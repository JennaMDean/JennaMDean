# Oasis Hotel Reservation & Management System

**Systems analysis and database design case study** | MIS581, 2026

**Status:** Academic analysis and design complete; independent PostgreSQL implementation in progress.

## Overview

Oasis is an educational case study for a proposed, single-property hotel management system. The goal was to design a unified system for reservations, room availability, guest stays, housekeeping, folios and verified payment records, management reporting, and employee access.

The project models hypothetical operational problems and proposed solutions. It is not based on verified hotel performance data, does not represent the hotel's actual installed software, and has not been deployed.

## My contribution

I completed approximately half of this two-person graduate project, working in systems analysis, design, and quality review. My contributions included:

- Developing and refining system requirements and workflow documentation.
- Creating UML model alternatives, including use case, class, and sequence diagrams.
- Reviewing relational data models and the consistency of database relationships, fields, and proposed indexes.
- Checking the reservation and checkout workflows against the data and process models.
- Participating in feasibility assessment, reviewing technical assumptions, and evaluating the proposed system.
- Verifying and reviewing selected editable Microsoft Visio models.

My academic project partner contributed the other portion of the collaborative work, including project coordination, document integration, model development, and review. The final design and recommendation were team deliverables. The partner is intentionally not identified here.

## Proposed solution

The design follows a room-type-first reservation model. A booking reserves a room category for a date range; a specific numbered room is allocated during check-in only when it is ready and available. Separate cleaning, occupancy, and service statuses allow housekeeping and front desk operations to stay synchronized.

| Area | Proposed behavior |
| --- | --- |
| Reservations | Check type-level room capacity before creating or updating bookings. |
| Guest stays | Assign a clean, vacant, in-service room at check-in. |
| Housekeeping | Track related status transitions; checkout marks the room as needing cleaning. |
| Finance | Separate charges from payment and refund records; count only verified results as settled. |
| Access and audit | Restrict staff operations according to role and retain change history. |
| Reports | Provide occupancy, reservation, and financial summaries. |

### Conceptual data model

This is a newly drawn, simplified portfolio illustration of the collaborative design, not an original course submission. The final physical database will include additional constraints and attributes.

```mermaid
erDiagram
  GUEST ||--o{ RESERVATION : makes
  ROOM_TYPE ||--o{ RESERVATION : requested
  ROOM_TYPE ||--o{ ROOM : classifies
  RESERVATION ||--o| STAY : leads_to
  ROOM ||--o{ STAY : assigned_to
  RESERVATION ||--o| FOLIO : billed_through
  FOLIO ||--o{ FOLIO_CHARGE : contains
  FOLIO ||--o{ PAYMENT_TXN : records
  ROOM ||--o{ ROOM_STATUS_EVENT : changes
  STAFF_ROLE ||--o{ STAFF_USER : assigned_to
  STAFF_USER o|--o{ ROOM_STATUS_EVENT : records
  STAFF_USER o|--o{ AUDIT_EVENT : initiates
```

### Sample design decision: preventing conflicting room bookings

Availability should be evaluated for each night of the requested stay, using a half-open date interval (arrival inclusive, departure exclusive). The proposed implementation will serialize or lock competing reservation operations, recheck inventory within the transaction, and enforce valid date ranges. A partial unique index on active stays is also planned to prevent two open stays from sharing the same physical room.

### Technical approach

- **Database:** PostgreSQL-style physical model (12 planned entities).
- **Modeling:** ERD, data flow diagrams, UML use cases, class diagrams, and sequence diagrams.
- **Architecture recommendation:** A configurable cloud property-management approach.
- **Security concepts:** least privilege, audit records, and payment references rather than stored card details.
- **Tools:** Microsoft Visio, SQL, technical documentation, systems analysis.

## Feasibility decision

The team compared a basic cloud solution, a configurable cloud solution, and a custom/on-premises solution using six weighted feasibility criteria. The configurable cloud option received the highest illustrative assessment (4.15/5) with an assumed initial budget of $60,000. The recommendation was conditional on further validation and vendor due diligence. These figures were classroom planning assumptions, not vendor quotes or observed business results.

## Next milestone: working PostgreSQL database

- [ ] Implement relational schema and constraints.
- [ ] Load synthetic guest, room, and reservation data.
- [ ] Test booking availability, check-in, and checkout.
- [ ] Validate indexes, reporting, payment states, and access controls.
- [ ] Practice and document backup and recovery.
- [ ] Publish reproducible SQL scripts and test evidence.

The portfolio implementation will be a separate, independent learning project using fictional data. No production deployment or tested implementation is claimed at this stage.

## Credits and privacy

Jenna M. Dean — systems analysis and design contributor; one of two academic project team members.

Academic project partner — co-contributor to the group design and deliverables.

This portfolio case study summarizes the joint MIS581 academic project in original wording. It does not include the original group submission, partner name, contact information, grading records, institutional materials, or real hotel guest data.
