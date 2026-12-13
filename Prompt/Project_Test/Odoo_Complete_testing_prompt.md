### ODOO 19 A-TO-Z FULL ERP QA, RED TEAM AUDIT & REMEDIATION PROTOCOL

#### 0. Environment, Addon Tiers & Blast-Radius Isolation (Strict Rules)
- **Project Root:** `/home/ashraful/Revision-Codes/Odoo19/practise_1/odoo`
- **Odoo 3-Tier Addon Architecture (DO NOT VIOLATE):**
  1. **Core Addons (`odoo/odoo/addons` — READ-ONLY):** `base`, `web`, `bus`, ORM, `ir.model.access`, `ir.rule`, `res.users`, `res.groups`.
  2. **Official Addons (`odoo/addons` — READ-ONLY):** `sale`, `purchase`, `stock`, `mrp`, `hr`, `hr_holidays`, `hr_expense`, `hr_attendance`, `account`, `contacts`, `website`, `point_of_sale`, `project`.
  3. **Custom & Third-Party Addons (`custom_addons` & `thirdparty_addons` — ONLY EDITABLE ZONES):** All custom modules (`smart_proparties_erp`, `hospital`, `library`, `employee`, `school`, `invoice_extension`, etc.) plus third-party modules (`om_account_accountant`, `om_account_asset`, `account_reconcile_oca`, `hr_payroll_community`).
- **Strict Code Rule:** Do not modify files inside `odoo/odoo/addons` or `odoo/addons`. Every bug fix, view override, ACL (`ir.model.access.csv`), record rule (`ir.rule`), or controller patch MUST be implemented via clean inheritance inside `custom_addons/`.
- **Full-Stack Blast-Radius Isolation (DB + Filestore + Cron + SMTP):**
  1. **Clean DB & Filestore Clone:** Resolve `data_dir` from `odoo.conf` (fallback: `~/.local/share/Odoo`). Clone `<source_db>` into `<qa_db_name>` (`createdb <qa_db_name> && pg_dump <source_db> | psql <qa_db_name>`) AND clone its filestore (`cp -r <data_dir>/filestore/<source_db> <data_dir>/filestore/<qa_db_name>`) so existing attachments, images, and QWeb assets remain intact while protecting the primary DB.
  2. **Neutralize External Side Effects in `<qa_db_name>`:** Disable active outgoing mail servers (`ir.mail_server` -> `active=False`), disable automatic cron threads (`--max-cron-threads=0`), and bind the QA server to isolated ports (`--http-port=<qa_port> --gevent-port=<qa_gevent_port>`).
- **Git-Ignored QA Workspace:** Store all credentials, matrices, screenshots, and reports in `/tmp/odoo19_qa_a2z/` (verify `/tmp/odoo19_qa_a2z/` is outside the Git repo or listed in `.git/info/exclude` so test credentials never enter Git).

#### 1. Dynamic System, Module & Security Discovery
1. Parse `odoo.conf` to extract `addons_path`, `data_dir`, `http_port`, `workers`, `limit_memory_hard`, and `logfile`.
2. Query `ir.module.module` via Odoo CLI shell (`python3 odoo-bin shell -c <odoo.conf> -d <qa_db_name> --no-http`) to list **every installed module** grouped by tier (`core`, `official`, `thirdparty`, `custom`), plus all active `res.company` and branch records.
3. Parse every module inside `custom_addons/` (`__manifest__.py`, `models/`, `views/`, `security/ir.model.access.csv`, `security/*.xml`, `controllers/`, `wizards/`, `data/*.xml` crons, and QWeb reports) and write `/tmp/odoo19_qa_a2z/00_system_inventory.md`.

#### 2. Role Matrix & Persona Provisioning
- Via Odoo CLI shell, locate or provision dedicated test users across **all system and custom roles** and save credentials + exact `res.groups` XML IDs to `/tmp/odoo19_qa_a2z/01_role_matrix.md`:
  - `ROLE_01_ADMIN`: System Administrator (Settings, Company/Branch, Technical menus)
  - `ROLE_02_ACCOUNTANT`: Accounting & Finance (`om_account_accountant`, `om_account_asset`, Bank Reconciliation, General Ledger, P&L, Balance Sheet, Taxes, Multi-Currency FX, Lock Dates)
  - `ROLE_03_PURCHASE`: Purchase Officer (RFQs, POs, Vendors, Landed Costs)
  - `ROLE_04_INVENTORY`: Inventory / Warehouse Manager (2-step/3-step Receipts & Deliveries, Internal Branch Transfers, Variants, Serial/Lot Tracking, FIFO/AVCO Valuation, Scrap, MTO Reordering Rules)
  - `ROLE_05_SALES`: Sales User & Sales Manager (Customers, Quotations, Sales Orders, Invoicing)
  - `ROLE_06_MRP`: Manufacturing User (Parts, Finished Goods, BOMs, Manufacturing Orders, Unique Serial Generation, Produce All)
  - `ROLE_07_HRM`: HR & Payroll Officer (Employees, Resume/Skills, Attendance Check-In/Out, Time Off Allocations/Approvals, Public Holidays, Expenses, Salary Rules/Structures, Payslips)
  - `ROLE_08_CUSTOM`: Every custom security group discovered inside `custom_addons/*/security/*.xml`
  - `ROLE_09_PORTAL`: External Portal User & Public Signup User (`/my/home`, `/my/orders`, `/my/invoices`, custom portal routes)

#### 3. Five-Layer A-to-Z Execution Engine (Zero-Fake-Pass)
Execute Layers A through E sequentially and log all evidence to `/tmp/odoo19_qa_a2z/02_master_qa_report.md`:

- **Layer A — Native Automated Test Suite (`odoo-bin --test-enable`):**
  - Execute built-in Python `TransactionCase` / `HttpCase` suites for all custom modules:
    `python3 odoo-bin -c <odoo.conf> -d <qa_db_name> --test-enable --test-tags /<custom_module_1>,/<custom_module_2> --stop-after-init`
- **Layer B — Single-Role Exhaustive UI & RPC Sweep (Per Role in `01_role_matrix.md`):**
  - Test login, logout, session cookie attributes, password reset flow, and public portal registration.
  - Traverse **every accessible top menu, submenu, list/kanban/form/pivot/graph/calendar view, search filter, group-by, action button, wizard, smart button, and PDF/QWeb print (`wkhtmltopdf`)** across both `base`/official modules and `custom_addons/`.
  - Checkpoint state every 20 actions to prevent session/browser timeout loss.
- **Layer C — Cross-Role End-to-End Business Chains (Multi-User Handoffs):**
  1. **Master Data & Multi-Branch Setup (`ROLE_01`):** Company/Branch setup, BDT (`l10n_bd`), multi-step warehouse routes, Product with Variants + Unique Serial Number + FIFO Perpetual Valuation.
  2. **Procure-to-Pay, Landed Cost & Vendor Refunds (`ROLE_03` -> `ROLE_04` -> `ROLE_02`):** Create PO -> Receive partial + Backorder & Product Return -> Create Vendor Refund (Credit Note) + Bank Statement Reconciliation & Un-reconciliation test -> Add Service Landed Cost (`By Quantity`) on Vendor Bill -> Compute & Validate Landed Cost -> Register Payment -> Reconcile Bank Statement -> Verify General Ledger (`Stock Valuation`, `Outstanding Payments`, `Account Payable`).
  3. **Order-to-Cash, Multi-Step Warehouse & Replenishment (`ROLE_05` -> `ROLE_04` -> `ROLE_02`):** Test 2-step/3-step warehouse routes, Internal Branch Transfer, Scrap operation, and MTO Auto-Reordering Rule -> Create Quotation -> Confirm SO -> Trigger MTO/Reordering -> Validate Delivery -> Create Regular Invoice -> Register Payment & Reconcile Bank Statement -> Verify Profit & Loss & Balance Sheet.
  4. **Make-to-Stock / MRP (`ROLE_06` -> `ROLE_04`):** Create Parts & Finished Good -> Define BOM -> Confirm MO -> Generate Unique Serials & `Produce All` -> Verify on-hand stock (`stock.quant`) & valuation entries.
  5. **Hire-to-Retire, Expenses & Payroll (`ROLE_07` -> `ROLE_01`):** Create Employee + linked User -> Log Attendance -> Allocate & Approve Paid Time Off (verify balance deduction) -> Submit & Approve Employee Expense (`hr.expense`) -> Configure Salary Rules (`Basic 60%` + `House Rent 40%`) & Structure -> Compute & Confirm Payslip -> Print Payslip PDF & verify salary journal entry.
  6. **Fixed Assets Full Lifecycle (`ROLE_02`):** Create Asset Category (Linear, 24 entries, Prorata Temporis) -> Create Asset manually & from Vendor Bill -> Compute Depreciation & Confirm -> Run depreciation entry -> Test Asset Disposal/Sell -> Verify Depreciation Board & GL entries.
  7. **Point of Sale Session Lifecycle (`point_of_sale`, if installed):** Open POS Session -> Process Cash & Card orders + Customer Receipt -> Close Session -> Verify POS closing journal entries & stock deduction.
  8. **Tax (VAT/AIT), Multi-Currency FX & Fiscal Lock Date (`ROLE_02`):** Post Vendor Bill & Customer Invoice with local VAT/Tax -> Test foreign currency payment with exchange rate delta (verify FX Gain/Loss entry) -> Set Fiscal Lock Date and confirm backdated posting raises `UserError`.
  9. **Custom Addons, Crons & API Endpoints (`ROLE_08`):** Execute every custom workflow, `@api.onchange`, `@api.constrains` negative validation, `ir.cron` scheduled action (`method_direct_trigger()`), custom `@http.route` JSON/HTTP endpoints, and QWeb reports in `custom_addons/`.
- **Layer D — Red Team & OWASP Security Audit:**
  - **RBAC & Privilege Escalation:** Attempt direct URL (`/web#model=...`) and JSON-RPC (`call_kw`) reads/writes/deletes across unauthorized models and restricted buttons for every non-admin role.
  - **IDOR & Attachment Isolation:** With `ROLE_09_PORTAL` and standard internal users, tamper with record IDs in `/my/orders/<id>`, `/my/invoices/<id>`, `/web/content/<ir.attachment_id>`, and custom portal endpoints to verify strict access isolation.
  - **Multi-Company / Branch Leakage:** Verify users restricted to Company A / Branch 1 cannot read or mutate Company B / Branch 2 records.
  - **Static & Runtime `.sudo()` / Injection Hygiene:** Scan `custom_addons/` for unsafe `.sudo()` calls exposed to Portal/Public routes, and test XSS payloads, SQLi strings, negative quantities, and duplicate serial numbers on custom forms and controllers.
- **Layer E — Scoped Performance, N+1 ORM & Concurrency Gate:**
  - **N+1 Query Audit:** Profile key custom list/form views and heavy reports using Odoo's query counter (`self.env.cr.sql_log_count`) and flag any single action exceeding 50 repetitive queries on the same table.
  - **Concurrency / Deadlock Check:** Run 5–10 parallel stock/invoice confirmations via Python `concurrent.futures` RPC calls to confirm zero unhandled PostgreSQL `SerializationFailure` / lock timeouts.
- **Zero-Fake-Pass & Data-Integrity Oracle:**
  1. **Log & Console Gate:** Tail `logfile` continuously. Any Python `Traceback`, `ERROR`, `WARNING` (access/ORM/deprecated field), QWeb rendering failure, HTTP 500, or browser JS console error marks the test case **FAIL**.
  2. **Accounting & Stock Invariant Gate:** After Layer C completes, verify via ORM/SQL on `<qa_db_name>`:
     - `ROUND(SUM(debit) - SUM(credit), 2) == 0` across all posted `account.move.line` records.
     - No orphan `stock.move` stuck in `confirmed`/`assigned` state for completed orders, and `stock.quant` quantities match `stock.valuation.layer` totals for FIFO perpetual products.

#### 4. Git Baseline & Atomic Custom-Addon Remediation Loop
1. Commit any QA test fixtures on a dedicated branch (`qa/a2z-erp-audit`), never directly on `production`:
   `git checkout -b qa/a2z-erp-audit && git add custom_addons/ && git commit -m "test(qa): add A-to-Z ERP audit fixtures"`
2. For each `FAIL` in `/tmp/odoo19_qa_a2z/02_master_qa_report.md`:
   - Isolate root cause (Python ORM/business logic, XML view inheritance, `ir.model.access.csv`, `ir.rule`, QWeb template, or `__manifest__.py` depends).
   - Patch **only** inside `custom_addons/`.
   - If the failed test left partial/corrupted transactions in `<qa_db_name>`, drop and re-clone `<qa_db_name>` from `<source_db>` + filestore first.
   - Upgrade affected custom module via CLI and clear compiled web asset bundles if XML/JS changed:
     `python3 odoo-bin -c <odoo.conf> -d <qa_db_name> -u <custom_module> --stop-after-init`
   - Restart the QA Odoo instance, re-run the failed test + negative RBAC check, and commit atomically:
     `git commit -m "fix(<custom_module>): <concise_root_cause_fix>"`

#### 5. Final Full Regression & Production Release Gate
- Re-run Layers A, B, C, D, and E from start to finish on a fresh DB + filestore clone to confirm all test cases pass with zero server tracebacks.
- Merge `qa/a2z-erp-audit` into `production` only after full sign-off:
  `git checkout production && git merge --no-ff qa/a2z-erp-audit -m "chore(release): pass A-to-Z Odoo 19 ERP QA suite" && git push origin production`
- Clean up temporary QA artifacts after sign-off: drop the QA database (`dropdb <qa_db_name>`) and remove its cloned filestore (`rm -rf <data_dir>/filestore/<qa_db_name>`).
