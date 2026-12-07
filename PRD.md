# FloorPulse — Product Requirements Document

**Status:** Draft, derived from README.md, DEVNOTES.md, and implementation history
**Last updated:** 2026-08-24

---

## 1. Summary

FloorPulse is a field operations platform that connects sales, maintenance, warehouse, and quality control (QC) teams to the business in real time, from their phones. It is built as a Frappe custom app on top of **ERPNext v16 / Frappe v16**, with a **Flutter** mobile front-end (iOS + Android). FloorPulse extends ERPNext rather than replacing it: field activity is captured on-device and written directly into ERPNext as the system of record.

## 2. Problem Statement

Field teams — sales reps, maintenance technicians, warehouse workers, QC inspectors — generate business-critical data every day (site visits, job outcomes, stock movements, inspection results). Today that data is captured in notebooks, WhatsApp messages, or memory, and reaches the ERP late, incomplete, or not at all. Supervisors lack real-time visibility, and there is no auditable trail linking field activity back to source ERP documents.

## 3. Goals

- Put the right digital form in front of the right field worker at the right moment.
- Write every field activity directly into ERPNext (or FloorPulse DocTypes that extend it), with no manual re-entry or reconciliation step.
- Give supervisors real-time visibility into field activity instead of end-of-shift or end-of-week reporting.
- Produce an auditable, timestamped record for every visit, job, task, and inspection.
- Support offline field work with sync-on-reconnect.
- Reuse ERPNext/Frappe DocTypes wherever they already fit; add custom DocTypes only where ERPNext has a genuine gap.

### Non-Goals

- FloorPulse is not a replacement for ERPNext's financials, inventory, HR, or CRM modules — it is a mobile capture layer on top of them.
- FloorPulse does not introduce a parallel API or auth server; it uses the standard Frappe REST/Resource API and session/token auth.
- Where ERPNext already has a fitting DocType (Quality Inspection, Asset Repair, Maintenance Visit, Work Order, Job Card, Purchase Receipt, Pick List, Stock Entry, etc.), FloorPulse does not duplicate it.

## 4. Target Users / Roles (Shells)

The app is role-based; each user is assigned a "shell" that determines their dashboard and navigation:

| Role / Shell | Demo user | Primary job |
|---|---|---|
| **Sales** | `sales` | Log customer site visits, GPS check-in/out, capture visit outcome, link to Sales Orders, take sales memos, log promise-to-pay |
| **Maintenance** | `maintenance` | Receive job assignments, log work performed against Assets, complete checklists, apply/remove LOTO, keep PM schedules and meter readings current |
| **Warehouse** | `warehouse` | Work a mobile task queue (GRN, put-away, picking, cycle count, returns), execute against linked stock documents, log gate entries |
| **Quality Control (QC)** | `qc` | Log pass/fail inspection results, raise NCRs and CAPA, apply/release quality holds, calibrate instruments, feed vendor scorecards |
| **Production** | `production` | Shop-floor visibility (Work Orders / Job Cards), downtime and Pareto reporting |

Auth is standard Frappe session/token auth (`Administrator`, or `username@floorpulse.local` + role password) — no custom auth server.

## 5. Product Pillars & Requirements

### 5.1 Sales — Site Visit Tracking
- Rep checks in at a customer site from their phone; GPS coordinates are captured automatically.
- Visit records purpose and outcome, and link directly to Sales Orders (`fp_visit_reference`).
- Sales Memo captures voice/note memos linked to a Customer or product interest.
- Promise to Pay captures a standalone commitment linked to Customer and optional Sales Invoice.
- Managers get accurate territory coverage and activity data without chasing reps.

### 5.2 Maintenance — Digital Job Cards
- Technicians receive job assignments on their phone.
- Each job captures asset, problem description, work performed, and a signed-off checklist before it can be closed.
- Lockout/Tagout (LOTO) register is linked to Asset / Asset Repair / Maintenance Visit; status changes auto-stamp `applied_on` / `removed_on`.
- PM schedules and meter readings (`fp_meter_readings` on Asset) stay current automatically — no backlog of paper job cards to transcribe.

### 5.3 Warehouse — Mobile Task Queue
- Workers pick tasks from a queue: GRN, put-away, picking, cycle count, or returns (Warehouse Task).
- Each task links to its source document (Purchase Receipt, Sales Order, etc.); execution happens on the linked ERPNext stock document (Purchase Receipt, Pick List, Stock Entry, Stock Reconciliation).
- Gate Entry logs vehicle/party in-gate (purpose, driver, status).
- Material Return captures a return request (customer / store / supplier); warehouse execution stays on the Warehouse Task "Returns Processing" flow.
- Supervisors get live bin-level visibility without paper handoffs or end-of-shift reconciliation.

### 5.4 Quality Control — Inspection Logs
- Inspectors log pass/fail results, sample size, and defect count against incoming stock or finished goods (ERPNext Quality Inspection).
- NCR (Non-Conformance Report) captures item, qty rejected, disposition, and CAPA fields for manufacturing non-conformances.
- Quality Hold applies/releases a hold on an item (optionally by batch), with timestamps.
- Calibration tracks instrument/Asset calibration due date, result, and next due date.
- Vendor Scorecard provides a lightweight supplier quality/delivery rating, feeding an auditable quality trail over time.
- Customer Complaint captures complaint and resolution.

### 5.5 Cross-Cutting
- **Notifications:** FloorPulse Notification is an in-app alert per user/shell (`unreadNotifications` surfaces on every dashboard payload).
- **Dashboards:** each shell has a role-specific dashboard (`floorpulse.api.dashboard.get`) with KPIs matched to that shell.
- **Scan:** barcode/QR-style lookup (`floorpulse.api.scan.resolve`) resolves a scanned code to a DocType + name and navigates to it.
- **Reporting:** Pareto Analysis (defect Pareto, `ref_doctype` NCR) and Downtime Log (machine downtime, `ref_doctype` Asset Repair) query reports.

## 6. Key Benefits (Value Proposition)

| Benefit | Description |
|---|---|
| Mobile-first | Works on any Android or iOS device — no laptop required in the field |
| ERP-native | Built on ERPNext; all data lives in the existing system, no sync/middleware required |
| Real-time visibility | Supervisors see field activity as it happens, not at end of shift |
| Auditable records | Every visit, job, task, and inspection is timestamped and traceable |
| Offline-capable | Field teams can work without a data connection and sync when back online |

## 7. System Architecture

- **Backend:** ERPNext v16 / Frappe v16, deployed via Docker (`frappe_docker`-style compose: `backend`, `websocket`, `queue-short`, `queue-long`, `scheduler`, `frontend`). FloorPulse ships as a custom Frappe app under `backend/floorpulse/`, installed via `after_install` / `after_migrate` hooks (`setup/install.py`).
- **Frontend:** Flutter app (`app/`) targeting iOS and Android (web/desktop targets present for development). Role-based dashboards and scan screens are implemented per shell (production, QC, warehouse, sales, maintenance).
- **API surface:** No parallel API layer. The app uses the standard Frappe Resource API (`/api/resource/<DocType>`) plus a small set of custom whitelisted methods under `floorpulse/api/` (`auth.py`, `dashboard.py`, `maintenance.py`, `notifications.py`, `production.py`, `qc.py`, `sales.py`, `scan.py`, `warehouse.py`, `utils.py`) for aggregations (dashboards) and atomic multi-doc posting that the generic Resource API can't express in one call.
- **Data model philosophy:** FloorPulse adds custom DocTypes only where ERPNext has no equivalent (see §8). Everything else — inspections, repairs, work orders, stock movements, quotations, leads — uses built-in ERPNext/Frappe DocTypes, extended with custom fields where needed (e.g., `fp_visit_reference` on Sales Order, `fp_grn_task_reference` on Purchase Receipt, `fp_segment` on Customer, packing fields on Delivery Note).

## 8. Custom DocTypes

| DocType | Purpose | Explicitly not |
|---|---|---|
| Customer Visit | Sales site check-in/out, purpose, GPS, outcome | — |
| Warehouse Task | Mixed mobile queue (GRN / put-away / pick / cycle count / transfer / returns); execution on linked stock doc | — |
| NCR | Manufacturing non-conformance + CAPA fields | ERPNext ISO "Non Conformance" |
| LOTO | Lockout/tagout register linked to Asset / Asset Repair / Maintenance Visit | — |
| Gate Entry | Vehicle/party in-gate log | — |
| Sales Memo | Voice/note memo linked to Customer / product interest | — |
| Promise to Pay | Standalone PTP linked to Customer and optional Sales Invoice | — |
| Vendor Scorecard | Lightweight supplier quality/delivery rating | ERPNext "Supplier Scorecard" |
| Calibration | Instrument/Asset calibration due date, result, next due | — |
| Quality Hold | Hold/release of item (optional batch) with timestamps | — |
| Material Return | Return request (customer/store/supplier) | — |
| Subcontract Challan | Shop-floor send/receive vs a supplier | ERPNext "Subcontracting Order" |
| Customer Complaint | Complaint and resolution | — |
| FloorPulse Notification | In-app alert for a user/shell | Frappe "Notification" |

FloorPulse deliberately reuses ERPNext/Frappe DocTypes for: Quality Inspection, Asset Repair, Maintenance Visit, Asset Maintenance Log, Work Order, Job Card, Purchase Receipt, Pick List, Stock Entry, Stock Reconciliation, Delivery Note, Quotation, Lead, File (attachments), and Workflow (approvals).

## 9. Delivery Status & Roadmap

Development is tracked as phases across two tracks — **Backend (B1–B3)** and **App integration (Phase 0–8)**.

**Implemented today:**
- Backend: wrapper hardening, aggregation endpoints, notification hooks, API test suite (Phases B1–B3).
- App: HTTP client wired to the real backend for auth (login/logout, `get_session`), all five role dashboards (`dashboard.get`), and scan (`scan.resolve`). A `--dart-define=USE_MOCK=true` flag can restore the legacy mock login/KPI/scan path for demos.

**Not yet implemented (mock data in the app):**
- List/detail CRUD screens for Production, QC, Warehouse, Sales, and Maintenance shells (Phases 4–8) — these still import `*_mock_data.dart` and need to move to the generic Resource API (`GET`/`POST`/`PUT`/`DELETE` on `/api/resource/<DocType>`) plus `frappe.client.submit` for submittable docs.
- "Coming soon" flows in the Flutter app: vendor scorecard, calibration, hold/release UI, returns, subcontracting, new quote/lead creation (lists already exist), complaints, notifications list, Profile/Settings/Help, PM rescheduling, evidence photo capture. The backing DocTypes already exist; only the Resource wiring and UI are pending.

## 10. Success Metrics (proposed — not yet instrumented)

- % of field activity (visits, jobs, tasks, inspections) captured same-day vs. captured via manual backfill.
- Median time from field event to ERP record visibility for a supervisor.
- Reduction in paper/WhatsApp-sourced reports reaching operations teams.
- Adoption: daily active users per shell vs. seat count.
- Data completeness: % of Customer Visits / NCRs / Warehouse Tasks closed with all required fields vs. left incomplete.

## 11. Open Questions

- Offline sync conflict resolution strategy (last-write-wins vs. queued replay) is not yet documented — needs definition before Phase 4–8 CRUD goes offline-capable.
- Push notification delivery mechanism for FloorPulse Notification (in-app only today, or also OS-level push?).
- Multi-tenant / multi-company support beyond the single "FloorPulse Demo" seeded company.
- Photo/signature evidence capture UX and storage policy (size limits, retention) beyond generic File attachments.
