# Design Document: County Tool Library System

**Team Members:**\
Joshua Samuel\
Talan Aria\
Brent Grossman

---

## 1. Overview

The County Tool Library System is a standalone, web-based platform that allows patrons (adult county residents aged 18 and older) to browse the tool catalog, join or cancel waitlists, sign a one-time electronic liability waiver, renew loans, and view account balances. Library staff use the system to verify patron photo IDs, process barcoded checkouts and returns, inspect tool kits, assess late or lost-item fees, manage maintenance states, manage inventory, and print operational reports.

While the system operates independently from the existing book library system, it integrates in real time with the County Membership & Authorization API for cardholder validation and employee sign-in. It also uses the County Text/Email Notification System for hold alerts and due-date reminders. The database schema and service layer are partitioned by branch locations to support future expansion beyond the initial Tool Library location.

---

## 2. Actors

### Human Actors
* **Public User (Unauthenticated):** Any visitor accessing the web catalog to search, filter, and view tool availability, loan durations, and live waitlist counts.
* **Patron (Authenticated Cardholder):** An active County Library cardholder aged 18+ who resides in the county. Patrons can join/cancel waitlists, sign the one-time electronic liability waiver, view active loans/fees, and execute a one-time loan renewal.
* **Clerk:** Front-desk staff responsible for verifying patron cards and physical photo IDs, issuing new library cards via the Membership API, processing tool checkouts and check-ins, verifying kit contents, collecting in-person fees, flagging tools as In Maintenance, placing assisted waitlist holds, and running operational reports.
* **Cataloger:** Inherits all **Clerk** permissions, plus authority to add new or donated tools/kits, assign internal barcoded IDs, configure loan durations and replacement values, update tool metadata, and retire non-loaned items.
* **Manager:** Inherits all **Cataloger** permissions, plus authority to add/remove staff accounts and assign or modify employee roles (Clerk, Cataloger, Manager).

### External System Actors
* **County Membership & Auth API:** Existing county service providing real-time validation of patron library cards (active status, age >= 18, county residency), card issuance, and employee authentication.
* **County Text/Email Notification System:** Existing county messaging gateway used to dispatch hold-ready alerts, waitlist confirmations, and upcoming/overdue reminders.
* **Local Hardware (Client-Side):** Barcode scanners and local label/receipt printers.

---

## 3. Goals / Non-Goals

### Goals
* **Independent Tool Circulation:** Manage tool loans, waitlists, maintenance states, and late/lost fee ledgers completely separate from the book circulation system.
* **Eligibility & Policy Enforcement:** Restrict tool borrowing to active adult (18+) county residents with a signed electronic waiver on file, enforce the 5-tool concurrent checkout cap, and allow one-time renewals when no waitlist exists.
* **Waitlist & Hold Management:** Allow patrons (or staff on their behalf) to join or cancel waitlists at any time, automatically advancing the queue if a patron does not pick up a ready tool within 3 days.
* **Due-Date & Fee Calculation:** Support variable loan durations up to 14 calendar days, shift due dates falling on closed days to closing time on the next open day, apply a 1-day grace period, and calculate daily late fees ($1/day standard, $3/day high-demand, capped at the replacement value or $20, whichever is lower) or full replacement value for lost items.
* **Kit & Maintenance Tracking:** Track multi-piece kits as single barcoded items with component checklists, allow staff to mark damaged or incomplete tools as In Maintenance without disrupting the waitlist queue, and retain borrowing, damage, loss, and maintenance history indefinitely.
* **Inventory, Staff Admin & Reporting:** Enable Catalogers and Managers to manage inventory, Managers to administer staff roles, and all staff to generate and export operational reports.
* **Preexisting Patron Access:** Allow existing eligible cardholders to reserve and borrow tools using their current county library card number without creating a separate tool-library account.
* **Multi-Location Readiness:** Prepare inventory, operating hours, and circulation records to be sorted by specific branch location for when a second location opens.


### Non-Goals
The following are beyond the scope of the system and are not required for the solution:
* **No Book Integration:** No synchronization with book loans, book holds, or book overdue blocks.
* **No Native Mobile Applications or Digital Wallet Cards:** No native iOS/Android mobile applications or linking county library cards to smartphones/digital wallets.
* **Self-Checkout Kiosks:** Patrons cannot checkout tools themselves; all physical hand-offs require staff verification of physical ID and kit condition.
* **Online Payment Processing:** No online fine payment; all fees are collected in person at the desk.
* **Deposits, Membership Fees, or Training Certification:** No rental fees, security deposits, patron repair charges for accidental damage, or mandatory tool-training tracking.
* **Standalone Consumables:** Consumables (sandpaper, blades) are neither cataloged nor loaned outside of parent kits.

---

## 4. Constraints

* **Hosting & Infrastructure:** The system must be hosted on County IT-provided server infrastructure and use the existing County Membership & Auth API and Text/Email Notification System.
* **Browser & Accessibility Compliance:** Must conform to WCAG 2.1 Level AA accessibility standards and render cleanly across desktop browsers and mobile viewports.
* **Operating Hours & Closed-Day Logic:** Operating hours (`8:00 AM – 6:00 PM Mon–Sat`, `10:00 AM – 5:00 PM Sun`) and branch closed dates must be enforced so due dates and grace periods always roll forward to closing time on the next open business day.
* **Separation of Payment Systems:** Because book inventory and tool inventory reside in separate systems, the existing online payment portal cannot be used for tool fines.
* **Barcodes:** All physical tools and kits must use internal barcoded IDs compatible with the library's existing barcode scanners.
* **Tool Limit:** Patrons may check out a maximum of 5 tools at one time, and individual loan periods cannot exceed 14 calendar days.
* **Adding Locations:** The database and branch configuration must support adding multiple tool-lending locations in the future.

---

## 5. Assumptions

* **Membership API Reliability & Schema:** The County Membership & Auth API will provide real-time responses for card validity, age (18+), residency, and staff single sign-on.
* **Staff Discipline on Physical Checks:** Clerks reliably inspect physical photo IDs at checkout and verify kit inventory lists at check-in.
* **Initial Launch:** The system will support the county's base of ~100,000 cardholders (~5,000 monthly active users) and launch with ~50 tool types (~200 borrowable items).
* **Atomic Operations:** Database operations for checkouts, waitlist promotions, and renewals will execute atomically so two patrons cannot claim the same physical tool or waitlist slot concurrently.
* **Unconfirmed Policy Rules:** These rules were not stated by the client and are pending confirmation: a loan cannot be renewed while the tool has a waitlist; a patron with 5 active loans cannot join a waitlist; an unpaid tool fee balance blocks new checkouts and waitlist holds; and a tool marked lost is billed its full replacement value immediately instead of accruing capped late fees.

---

## 6. Non-Functional Requirements

* **Performance & Scale:** Sized to support 100,000 total cardholders, 5,000 monthly active users, and 200+ physical items. API p95 response time must be < 300 ms for catalog searches and barcode lookups, and < 800 ms for transactions involving external API calls.
* **Availability & Reliability:** 99.5% uptime during operating hours (`8:00 AM – 6:00 PM Mon–Sat`, `10:00 AM – 5:00 PM Sun`). Background jobs (waitlist expiration, overdue fee accrual) must be idempotent so retries never double-bill patrons or skip queue positions.
* **Data Durability & Retention:** Zero data loss. Circulation, damage, loss, and maintenance logs must be retained indefinitely without archival deletion.
* **Security & Privacy:** TLS 1.2+ for all traffic; role-based access control (RBAC) enforced server-side on every endpoint; audit logging of all fee overrides, lost-item markings, and staff role changes; minimal PII caching (patron age/residency verified dynamically via Membership API rather than duplicating sensitive identity records).
* **Usability & Accessibility:** Keyboard-navigable forms, semantic HTML, ARIA labels, minimum 4.5:1 color contrast (WCAG 2.1 AA), and full layout responsiveness down to 360 px mobile width.

---

## 7. Component Diagram and Description

```mermaid
flowchart TB
    subgraph Client ["Client Layer (Responsive Web & Kiosk)"]
        PatronUI["Patron Catalog & Account Web UI"]
        StaffUI["Staff Circulation & Admin Web UI"]
        ScannerHW["Barcode Scanner & Label Printer"]
    end

    subgraph AppServer ["County Application Server"]
        Gateway["Web Server / API Router & RBAC Middleware"]
        CatalogSvc["Catalog & Inventory Service"]
        CircSvc["Circulation & Fee Engine"]
        WaitlistSvc["Waitlist & Hold Scheduler"]
        AdminSvc["Staff & Location Admin Service"]
        ReportSvc["Operational Reports Service"]
        CronWorker["Background Scheduler"]
    end

    subgraph DataLayer ["Persistence Layer"]
        DB[("Relational Database (PostgreSQL)")]
    end

    subgraph External ["County External Systems"]
        MemberAPI["County Membership & Authorization API"]
        NotifyAPI["County Text/Email Notification System"]
    end

    PatronUI -->|HTTPS / JSON| Gateway
    StaffUI -->|HTTPS / JSON| Gateway
    ScannerHW -.->|Barcode Input / Print| StaffUI

    Gateway --> CatalogSvc
    Gateway --> CircSvc
    Gateway --> WaitlistSvc
    Gateway --> AdminSvc
    Gateway --> ReportSvc

    CronWorker -->|Expire 3-Day Holds| WaitlistSvc
    CronWorker -->|Accrue Fines & Dispatch Reminders| CircSvc

    CatalogSvc --> DB
    CircSvc --> DB
    WaitlistSvc --> DB
    AdminSvc --> DB
    ReportSvc --> DB

    CircSvc -->|Verify Card / 18+ / Residency| MemberAPI
    AdminSvc -->|Staff Sign-In / Issue Card| MemberAPI
    WaitlistSvc -->|Hold Ready / Confirmation| NotifyAPI
    CircSvc -->|Due / Overdue Alerts| NotifyAPI
```

### Component Descriptions
* **Client Layer (`PatronUI`, `StaffUI`, `ScannerHW`):** Responsive, WCAG 2.1 Level AA web interfaces for patrons and staff that render across desktop browsers and mobile viewports. Integrates with existing barcode scanners and local label/receipt printers.
* **Web Server / API Router & RBAC Middleware (`Gateway`):** Terminates HTTPS, validates employee sessions, enforces role-based access control (`Public`, `Patron`, `Clerk`, `Cataloger`, `Manager`) on every endpoint, and routes requests to internal services.
* **Catalog & Inventory Service (`CatalogSvc`):** Handles catalog search and filtering, live waitlist counts, internal barcode ID generation (`TL-XXXXX`), kit component checklists, tool additions/donations, retirements, and `In Maintenance` status updates.
* **Circulation & Fee Engine (`CircSvc`):** Enforces borrowing eligibility (18+ county resident, signed electronic waiver, 5-tool cap, no overdue/lost tools), records one-time electronic waivers, closed-day due-date shifting, one-time loan renewals, kit check-ins, and late/lost fee calculations.
* **Waitlist & Hold Scheduler (`WaitlistSvc`):** Manages FIFO waitlists per tool, promotes the next patron when a tool becomes `Ready to Borrow`, starts the 3-day pickup timer, and processes patron or staff cancellations.
* **Background Scheduler (`CronWorker`):** Runs idempotent scheduled checks to expire uncollected 3-day holds, advance waitlists, accrue daily late fees after the 1-day grace period, and queue due-date reminders.
* **Staff & Location Admin Service (`AdminSvc`):** Manages branch operating hours, closed dates, staff roles (`Clerk`, `Cataloger`, `Manager`), and proxies new library card issuance to the County Membership & Authorization API.
* **Operational Reports Service (`ReportSvc`):** Queries active and historical records to generate printable and CSV-exportable reports (`Overdue Items`, `Currently Checked Out`, `Tools in Repair`, and `Most-Borrowed Tools`).

---

## 8. Data Model

```mermaid
erDiagram
    LOCATION ||--o{ TOOL : houses
    LOCATION ||--o{ BRANCH_CLOSURE : observes
    TOOL ||--o{ TOOL_COMPONENT : contains
    TOOL ||--o{ LOAN : tracked_in
    TOOL ||--o{ WAITLIST_ENTRY : queued_for
    TOOL ||--o{ MAINTENANCE_LOG : has_history
    PATRON_RECORD ||--o{ LOAN : borrows
    PATRON_RECORD ||--o{ WAITLIST_ENTRY : places
    PATRON_RECORD ||--o{ FEE_LEDGER : incurs
    LOAN ||--o{ FEE_LEDGER : generates
    STAFF_ACCOUNT ||--o{ LOAN : processes
    STAFF_ACCOUNT ||--o{ MAINTENANCE_LOG : logs

    LOCATION {
        uuid location_id PK
        string branch_name
        string address
        jsonb operating_hours
        boolean is_active
    }

    BRANCH_CLOSURE {
        uuid closure_id PK
        uuid location_id FK
        date closed_date
        string reason
    }

    PATRON_RECORD {
        string card_number PK
        boolean waiver_signed
        timestamp waiver_signed_at
        int damage_incident_count
        int lost_item_count
        text staff_notes
    }

    STAFF_ACCOUNT {
        string employee_id PK
        string full_name
        string role
        boolean is_active
        timestamp updated_at
    }

    TOOL {
        string tool_id PK
        uuid location_id FK
        string name
        string category
        string tool_type
        int loan_duration_days
        decimal replacement_value
        decimal daily_late_rate
        string status
        boolean is_donated
        timestamp created_at
    }

    TOOL_COMPONENT {
        uuid component_id PK
        string tool_id FK
        string component_name
        int quantity
        boolean is_consumable
    }

    LOAN {
        uuid loan_id PK
        string tool_id FK
        string card_number FK
        string checkout_staff_id FK
        string checkin_staff_id FK
        timestamp checked_out_at
        date due_date
        boolean is_renewed
        timestamp returned_at
        string return_condition
        text condition_notes
    }

    WAITLIST_ENTRY {
        uuid waitlist_id PK
        string tool_id FK
        string card_number FK
        int queue_position
        string status
        timestamp joined_at
        timestamp notified_ready_at
        timestamp hold_expires_at
    }

    MAINTENANCE_LOG {
        uuid log_id PK
        string tool_id FK
        string reported_by_staff_id FK
        string issue_type
        text description
        boolean is_resolved
        timestamp created_at
        timestamp resolved_at
    }

    FEE_LEDGER {
        uuid fee_id PK
        string card_number FK
        uuid loan_id FK
        string fee_type
        decimal amount_assessed
        decimal amount_paid
        string status
        string collected_by_staff_id FK
        timestamp created_at
        timestamp paid_at
    }
```

### Key Schema Notes
* **Minimal PII Caching (`PATRON_RECORD`):** Stores only tool-library-specific state (`waiver_signed`, `damage_incident_count`, `lost_item_count`, `staff_notes`) keyed by `card_number`. Patron name, age, residency, and card validity are verified dynamically via the County Membership & Authorization API.
* **Multi-Location Partitioning:** `TOOL` and `BRANCH_CLOSURE` link directly to `LOCATION` (`location_id`) so inventory, operating hours, and holiday schedules scale cleanly when additional branches open.
* **`TOOL.status` Values:** `Ready to Borrow` | `Checked Out` | `In Maintenance` | `Lost` | `Retired`.
* **`WAITLIST_ENTRY.status` Values:** `Waiting` | `Ready for Pickup` | `Fulfilled` | `Expired` | `Cancelled`.
* **`FEE_LEDGER.fee_type` Values:** `Late Fee` | `Lost Replacement`.

---

## 9. Interfaces

### Non-primitive types used across the system:
* `ToolStatus` - The current operational state of a tool. Possible values include `"Ready to Borrow"`, `"Checked Out"`, `"In Maintenance"`, `"Lost"`, and `"Retired"`.
* `StaffRole` - The authorization tier assigned to a library employee. Possible values include `"Clerk"`, `"Cataloger"`, and `"Manager"`.
* `WaitlistStatus` - The current state of a patron's hold or waitlist entry. Possible values include `"Waiting"`, `"Ready for Pickup"`, `"Fulfilled"`, `"Expired"`, and `"Cancelled"`.
* `ReportType` - Identifies which operational report to generate. Possible values include `"Overdue Items"`, `"Currently Checked Out"`, `"Tools in Repair"`, and `"Most-Borrowed Tools"`.
* `EligibilityResult` - Structured validation object returned from the County Membership & Authorization API and local tool records containing `isValid`, `isActive`, `isAdult`, `isCountyResident`, `waiverSigned`, `activeLoanCount`, and `hasRestrictions`.
* `ToolInput` - Structured payload containing `name`, `category`, `toolType`, `loanDurationDays`, `replacementValue`, `dailyLateRate`, `kitComponents`, and `locationId`.
* `Report` - Structured report object containing summary rows, timestamps, and CSV-exportable records for printing.

### Functions:
1. `CirculationService : verifyEligibility`
    * **Signature:** `verifyEligibility(cardNumber : string) -> EligibilityResult`
    * **Purpose:** Queries the County Membership & Authorization API in real time and checks local tool records to determine if a patron can reserve or borrow tools.
    * **Requires:** `cardNumber` must be a non-empty county library card identifier.
    * **Outcomes:** Confirms the card is active, belongs to a county resident aged 18 or older, and checks local records for unpaid fees, overdue or lost tools, signed waiver status, and active loan count (fewer than 5).
    * **Guarantees:** Returns an `EligibilityResult` detailing whether the patron is eligible to borrow or join a waitlist; blocks youth (under 18), non-resident, or delinquent tool accounts without checking Book Library System overdue status.
    * **Notes:** Enforces complete isolation between overdue books and tool borrowing privileges.

2. `CirculationService : signWaiver`
    * **Signature:** `signWaiver(cardNumber : string, agreed : boolean) -> boolean`
    * **Purpose:** Records a patron's one-time electronic liability waiver acceptance prior to their first tool checkout.
    * **Requires:** `cardNumber` must belong to a verified adult county resident; `agreed` must be `true`.
    * **Outcomes:** Updates the patron's local record with `waiverSigned = true` and logs the signature timestamp.
    * **Guarantees:** Returns `true` once the waiver is persisted in the database; returns `false` if the card number is invalid or `agreed` is `false`.
    * **Notes:** Patrons only need to complete this waiver once across all future checkouts.

3. `WaitlistService : joinWaitlist`
    * **Signature:** `joinWaitlist(cardNumber : string, toolId : string) -> string`
    * **Purpose:** Places an eligible patron onto the FIFO waitlist for a tool, either self-service via the website or assisted by a Clerk.
    * **Requires:** `verifyEligibility(cardNumber)` must pass without restrictions, `toolId` must exist and not be `"Retired"` or `"Lost"`, and the patron must have fewer than 5 active tool loans.
    * **Outcomes:** Appends a `WAITLIST_ENTRY` to the tool's queue and dispatches a confirmation alert through the County Text/Email Notification System.
    * **Guarantees:** Returns a unique `waitlistId` string upon success; returns an empty string or throws a validation error if the patron is ineligible or at the 5-tool cap.
    * **Notes:** Patrons may join waitlists even while a tool is `"Checked Out"` or `"In Maintenance"`.

4. `WaitlistService : cancelHold`
    * **Signature:** `cancelHold(waitlistId : string, cardNumber : string) -> boolean`
    * **Purpose:** Removes a patron from a tool's waitlist or cancels an active 3-day pickup hold.
    * **Requires:** `waitlistId` must exist in status `"Waiting"` or `"Ready for Pickup"` and belong to `cardNumber` (or be invoked by an authenticated Clerk or higher).
    * **Outcomes:** Marks the entry `"Cancelled"`; if the entry was `"Ready for Pickup"`, promotes the next waiting patron in FIFO order, starts their 3-day pickup window, and triggers a pickup notification.
    * **Guarantees:** Returns `true` once the cancellation and any queue advancement commit; returns `false` if the entry ID is invalid.
    * **Notes:** Also invoked automatically by the background scheduler when a 3-day pickup window expires without checkout.

5. `CirculationService : checkOutTools`
    * **Signature:** `checkOutTools(cardNumber : string, toolIds : List<string>, photoIdVerified : boolean, employeeId : string) -> boolean`
    * **Purpose:** Allows library staff to process the physical handover of up to five tools or kits to a verified patron.
    * **Requires:** `photoIdVerified` must be `true`, `waiverSigned` must be `true`, `employeeId` must belong to an active staff member, every tool in `toolIds` must have status `"Ready to Borrow"`, any tool with a `"Ready for Pickup"` waitlist entry may only go to the patron on that entry, and `(activeLoans + toolIds.size()) <= 5`.
    * **Outcomes:** Atomically creates `LOAN` records with due dates set to `loanDurationDays` (up to 14 calendar days, shifted forward past any closed branch dates), updates each tool's status to `"Checked Out"`, marks the patron's matching `"Ready for Pickup"` waitlist entry (if any) as `"Fulfilled"`, and logs the transaction to permanent history.
    * **Guarantees:** Returns `true` when all tools in the cart are checked out; rolls back the entire transaction and returns `false` if any eligibility rule or concurrency lock fails.
    * **Notes:** Enforces staff-mediated handoffs, physical photo ID inspection, and the one-time waiver prerequisite.

6. `CirculationService : renewLoan`
    * **Signature:** `renewLoan(loanId : string, cardNumber : string) -> date`
    * **Purpose:** Grants a patron a one-time loan extension equal to the tool's original loan duration.
    * **Requires:** `loanId` must be active and belong to `cardNumber`, `isRenewed` must be `false`, the loan must not be overdue, and the tool must have zero active waitlist entries.
    * **Outcomes:** Extends `dueDate` by `loanDurationDays` (automatically advancing to closing time on the next open business day if the new due date falls on a closed day) and sets `isRenewed = true`.
    * **Guarantees:** Returns the newly calculated `dueDate`; throws a conflict error if the loan was already renewed or if another patron is waiting.
    * **Notes:** Accessible via both the patron web account drawer and the staff desk.

7. `CirculationService : checkInTool`
    * **Signature:** `checkInTool(toolId : string, missingComponents : List<string>, needsServicing : boolean, notes : string, feePaidInPerson : boolean, employeeId : string) -> float`
    * **Purpose:** Processes a returned tool or kit, verifies kit components, calculates late fees after the 1-day grace period, and updates tool availability.
    * **Requires:** `toolId` must currently be `"Checked Out"`; if `missingComponents` is non-empty, `notes` must describe the missing parts.
    * **Outcomes:** Closes the active `LOAN`, calculates any late fee (`MIN(daysPastGrace * dailyLateRate, replacementValue, $20.00)`), records in-person payment if `feePaidInPerson` is `true`, updates status to `"In Maintenance"` (if `needsServicing` or missing components) or `"Ready to Borrow"`, and notifies the next patron on the waitlist if `"Ready to Borrow"`.
    * **Guarantees:** Returns the assessed late fee amount (`0.0` if returned within the 1-day grace period) and preserves waitlist queue positions during maintenance.
    * **Notes:** Clerks replenish simple kit consumables upon return without assessing damage charges to the patron.

8. `CirculationService : markToolLost`
    * **Signature:** `markToolLost(loanId : string, employeeId : string) -> float`
    * **Purpose:** Marks an unreturned tool as lost and bills the borrower for its full replacement cost.
    * **Requires:** `loanId` must represent an active unreturned loan; `employeeId` must belong to an active staff member.
    * **Outcomes:** Updates the tool's status to `"Lost"`, increments the patron's `lostItemCount`, and creates an unpaid `FEE_LEDGER` entry for the full `replacementValue` (overriding the `$20.00` late-fee cap).
    * **Guarantees:** Returns the billed `replacementValue` and locks the patron's borrowing privileges until the balance is paid in person.
    * **Notes:** Fulfils patron financial liability for lost items while keeping accidental damage free of charge.

9. `CatalogInventoryService : addInventoryItem`
    * **Signature:** `addInventoryItem(details : ToolInput, isDonated : boolean, staffId : string) -> string`
    * **Purpose:** Adds a newly purchased or donated tool or kit to a branch's inventory and generates an internal barcode ID.
    * **Requires:** `staffId` must belong to an active `Cataloger` or `Manager`; `loanDurationDays` must be between 1 and 14; `replacementValue` must be greater than `$0.00`.
    * **Outcomes:** Persists a new `TOOL` record and any `TOOL_COMPONENT` rows with status `"Ready to Borrow"` and generates a printable internal barcode (`TL-XXXXX`).
    * **Guarantees:** Returns the generated `toolId` barcode string upon successful persistence; throws an authorization error if invoked by a `Clerk`.
    * **Notes:** Donated tools follow the same intake workflow as purchased tools with `isDonated = true`.

10. `CatalogInventoryService : updateToolStatus`
    * **Signature:** `updateToolStatus(toolId : string, newStatus : ToolStatus, notes : string, employeeId : string) -> boolean`
    * **Purpose:** Lets staff move a tool that is not checked out between `"In Maintenance"` and `"Ready to Borrow"`, or retire it.
    * **Requires:** `toolId` must exist and not be `"Checked Out"`; `newStatus` must be `"In Maintenance"`, `"Ready to Borrow"`, or `"Retired"`; `employeeId` must belong to an active staff member, and only a `Cataloger` or `Manager` may set `"Retired"`.
    * **Outcomes:** Updates the tool's status and writes a `MAINTENANCE_LOG` entry with `notes`. Setting `"Ready to Borrow"` resolves open maintenance logs and, if the tool has a waitlist, promotes the next patron to `"Ready for Pickup"`, starts their 3-day pickup window, and sends a pickup notification.
    * **Guarantees:** Returns `true` once the status change and any waitlist promotion commit; returns `false` if the tool is checked out or the caller lacks permission.
    * **Notes:** Waitlist positions are preserved while a tool is `"In Maintenance"`.

11. `OperationalReportsService : generateReport`
    * **Signature:** `generateReport(type : ReportType, locationId : string, format : string) -> Report`
    * **Purpose:** Enables staff to generate and print or export operational reports for branch activity.
    * **Requires:** `type` must be a valid `ReportType`; caller must be an authenticated `Clerk`, `Cataloger`, or `Manager`.
    * **Outcomes:** Queries active and indefinite historical records for the requested branch (`Overdue Items`, `Currently Checked Out`, `Tools in Repair`, or `Most-Borrowed Tools`) and formats the output for printing or CSV download.
    * **Guarantees:** Returns a populated `Report` object matching the selected report type; returns an empty report structure if no records match.
    * **Notes:** Supports all four required operational reports from the staff portal.

12. `StaffAdminService : updateStaffRole`
    * **Signature:** `updateStaffRole(targetEmployeeId : string, newRole : StaffRole, managerId : string) -> boolean`
    * **Purpose:** Allows a Manager to add, remove, or change permission tiers (`Clerk`, `Cataloger`, `Manager`) for staff accounts linked to county employee credentials.
    * **Requires:** `managerId` must belong to an active `Manager`; `newRole` must be a valid `StaffRole`.
    * **Outcomes:** Updates the target employee's role and active status in the database and logs the administrative change.
    * **Guarantees:** Returns `true` once the updated role permissions are saved; returns `false` if authorization fails.
    * **Notes:** Enforces Manager-only staff administration controls.

## 10. Invariants
1. **Adult County Resident Gate:** No patron with an age under 18, non-county residency, or an inactive library card (per the County Membership & Authorization API) shall ever join a waitlist or check out a tool.
2. **One-Time Waiver Prerequisite:** A tool checkout transaction shall never commit unless the patron has a signed electronic liability waiver recorded on their account.
3. **Five-Tool Checkout Limit:** At any point in time, a single patron shall never hold more than 5 active tool loans simultaneously.
4. **Decoupled Delinquency Lockout:** A patron with any unpaid tool fee balance, any tool past its 1-day grace period, or any unreturned lost tool shall be blocked from new checkouts and waitlist holds, whereas overdue books in the Book Library System shall never block tool checkouts (and vice versa).
5. **Single Renewal Rule:** A loan shall be renewed at most once, only prior to becoming overdue, and only when the tool has zero active waitlist entries.
6. **Closed-Day Roll-Forward:** No loan due date, 1-day grace period expiration, or 3-day waitlist pickup deadline shall ever expire on a closed branch date or outside operating hours (`8:00 AM – 6:00 PM Mon–Sat`, `10:00 AM – 5:00 PM Sun`); any deadline landing on a closed date automatically advances to closing time on the next open business day.
7. **Late Fee Cap vs. Lost Liability:** Returned overdue tools (after the 1-day grace period ending at closing on the next open day) shall incur `$1/day` (standard) or `$3/day` (high-demand), strictly capped at the lower of the tool's replacement value or `$20.00`. Lost tools shall bypass the `$20.00` cap and bill the full replacement value, while accidental tool damage shall incur `$0.00` fee to the patron.
8. **Incomplete Kit & Maintenance Protection:** A tool with missing kit components or flagged as needing servicing shall never transition to Ready to Borrow; it must enter In Maintenance while keeping existing waitlist entries in their exact FIFO order.
9. **Indefinite Audit Retention:** Historical loan, maintenance, damage, and fee records shall never be deleted from the database; retired tools transition to Retired status so audit history remains intact indefinitely.

---

## 11. Failure Modes

| *ID* | *Failure* | *Detection* | *Response* | *Impact* | *Notification* |
| --- | --- | --- | --- | --- | --- |
| **FM-MEMBERSHIP-API-DOWN** | County Membership & Authorization API fails to respond within timeout or returns HTTP 5xx during card check or staff sign-in | `verifyEligibility` or staff SSO login catches a network timeout or 5xx error status | Fail closed for new checkouts and new staff logins with a clear status message; allow read-only catalog browsing and offline check-in queuing until API connectivity recovers. | New checkouts and reservations paused; returned tools still accepted | System error banner on Staff Dashboard and County IT API alert |
| **FM-NOTIFICATION-FAILURE** | County Text/Email Notification System fails to accept a hold-ready or due-date alert | Notification dispatch call returns an error status or times out | Commit the check-in or waitlist update in the database, store the alert in an internal outbox table for automatic retry, and flag the hold on the Staff Dashboard. | Patron alert delayed; tool remains safely reserved for the patron | Warning badge on Staff Dashboard so a Clerk can call the patron if retries fail |
| **FM-CONCURRENT-CHECKOUT-RACE** | Two clerks scan the same tool or a patron's 5th/6th tool simultaneously, or a renewal collides with a new waitlist request | Database row-level lock (`SELECT ... FOR UPDATE`) detects a conflicting status or loan count change | Abort the conflicting second transaction cleanly and display a conflict prompt instructing the staff member or patron to refresh. | Prevents double-lending or exceeding the 5-tool cap; minor prompt to retry | Inline validation alert on Staff or Patron UI |
| **FM-DB-CONNECTION-LOSS** | Database connection drops mid-transaction during checkout, check-in, or in-person fee payment | Persistence layer throws a connection timeout or transaction rollback exception | Roll back uncommitted changes to prevent partial state, display a retry prompt with idempotency protection so payments are not double-recorded, and log the outage. | Temporary pause on transactions until connection pool recovers | Critical database connectivity alert sent to County IT administrators |
| **FM-SCHEDULER-DOWNTIME** | Background scheduled job stops running overnight or over a holiday, delaying 3-day hold expirations or overdue checks | Health check detects missed execution window or overdue sweep lag | Run state-based sweeps (`holdExpiresAt < NOW()`) on recovery and calculate late fees dynamically from `(checkInDate - dueDate)` at check-in so delayed runs catch up accurately. | Temporary delay in automated hold expirations; no skipped queue positions or miscalculated fees | Background worker failure alert logged for County IT |
| **FM-KIT-INVENTORY-MISMATCH** | Returned kit is missing components or a tool listed as `"Ready to Borrow"` cannot be located on the shelf | Clerk unchecks a kit component at check-in or cannot locate a scanned tool during checkout | Block `"Ready to Borrow"` status, transition the item to `"In Maintenance"`, require condition/missing-part notes, and preserve the waitlist queue. | Tool held from circulation until missing part is recovered or repaired | Maintenance flag and condition notes logged on tool and borrower record |