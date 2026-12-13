### ODOO 19 A-TO-Z FULL ERP QA, RED TEAM AUDIT & REMEDIATION PROTOCOL

#### 0. Environment, Addon Tiers & Blast-Radius Isolation (Strict Rules)
- **Project Root:** `/home/ashraful/Revision-Codes/Odoo19/practise_1/odoo`
- **Odoo 3-Tier Addon Architecture (DO NOT VIOLATE):**
  1. **Core Addons (`odoo/odoo/addons` — READ-ONLY):** `base`, `web`, `bus`, ORM, `ir.model.access`, `ir.rule`, `res.users`, `res.groups`.
  2. **Official Addons (`odoo/addons` — READ-ONLY):** `sale`, `purchase`, `stock`, `mrp`, `hr`, `hr_holidays`, `hr_expense`, `hr_attendance`, `account`, `contacts`, `website`, `point_of_sale`, `project`.
  3. **Custom & Third-Party Addons (`custom_addons` & `thirdparty_addons` — ONLY EDITABLE ZONES):** All custom modules (`smart_proparties_erp`, `hospital`, `library`, `employee`, `school`, `invoice_extension`, etc.) plus third-party modules (`om_account_accountant`, `om_account_asset`, `account_reconcile_oca`, `hr_payroll_community`).
- **Strict Code Rule:** Never modify files inside `odoo/odoo/addons` or `odoo/addons`. Every bug fix, view patch, ACL (`ir.model.access.csv`), record rule (`ir.rule`), or controller fix MUST be implemented via clean inheritance in `custom_addons/`.
- **Full-Stack Blast-Radius Isolation (DB + Filestore + Cron + SMTP):**
  1. **Clean DB & Filestore Clone:** Clone the source database (`pg_dump <source_db> | psql <qa_db_name>`) AND clone its filestore (`cp -r <data_dir>/filestore/<source_db> <data_dir>/filestore/<qa_db_name>`) so attachments, images, and QWeb assets remain intact while protecting the primary DB.
  2. **Neutralize Side Effects in `<qa_db_name>`:** Disable active outgoing mail servers (`ir.mail_server` -> `active=False`), disable automatic cron threads (`--max-cron-threads=0`), and bind the QA server to an isolated port (`--http-port=<qa_port> --gevent-port=<qa_gevent_port>`) so it never collides with live instances or emails real partners.
- **Git-Ignored QA Workspace:** Store all credentials, matrices, screenshots, and reports in `/tmp/odoo19_qa_a2z/` (verify `/tmp/odoo19_qa_a2z/` is outside the Git repo / listed in `.git/info/exclude`).

#### 1. Dynamic Module & Dependency Discovery (Zero Omissions)
1. Parse `odoo.conf` to extract exact `addons_path`, `data_dir`, `http_port`, `workers`, `limit_memory_hard`, and `logfile`.
2. Query `ir.module.module` via Odoo CLI shell (`python3 odoo-bin shell -c <odoo.conf> -d <qa_db_name> --no-http`) to list **every installed module** grouped by tier (`core`, `official`, `thirdparty`, `custom`), plus all active `res.company` and branch records.
3. Generate `/tmp/odoo19_qa_a2z/00_system_inventory.md` mapping:
   - Every custom module in `custom_addons/` (`__manifest__.py` dependencies, models, menus, views, controllers, wizards, `ir.cron` jobs, QWeb reports).
   - Every base/official/third-party module active in the DB (`l10n_bd` BDT currency, `account`, `om_account_accountant`, `om_account_asset`, `account_reconcile_oca`, `sale`, `purchase`, `stock`, `mrp`, `hr`, `hr_holidays`, `hr_expense`, `hr_attendance`, `hr_payroll_community`, `portal`).

#### 2. Role Matrix & Persona Provisioning
- Via Odoo CLI shell, enumerate or provision test accounts across **all system roles** and save credentials + exact `res.groups` XML IDs to `/tmp/odoo19_qa_a2z/01_role_matrix.md`:
  - `ROLE_01_ADMIN`: System Administrator (Settings, Company/Branch, Technical menus)
  - `ROLE_02_ACCOUNTANT`: Accounting & Finance (`om_account_accountant`, `om_account_asset`, Bank Reconciliation, General Ledger, P&L, Balance Sheet)
  - `ROLE_03_PURCHASE`: Purchase Officer (RFQs, POs, Vendors, Landed Costs)
  - `ROLE_04_INVENTORY`: Inventory / Warehouse Manager (Multi-step Receipts/Deliveries, Internal Branch Transfers, Variants, Serial/Lot Tracking, FIFO/AVCO Valuation, Scrap, MTO Reordering Rules)
  - `ROLE_05_SALES`: Sales User & Sales Manager (Customers, Quotations, Sales Orders, Invoicing)
  - `ROLE_06_MRP`: Manufacturing User (Parts, Finished Goods, BOMs, Manufacturing Orders, Serial Generation, Produce All)
  - `ROLE_07_HRM`: HR & Payroll Officer (Employees, Resume/Skills, Attendance Check-In/Out, Time Off Allocations/Approvals, Public Holidays, Expenses, Salary Rules/Structures, Payslips)
  - `ROLE_08_CUSTOM`: Role(s) specific to each module in `custom_addons/`
  - `ROLE_09_PORTAL`: External Portal User & Public Signup User (`/my/home`, `/my/orders`, `/my/invoices`, custom portal routes)

#### 3. Four-Layer A-to-Z Execution Engine (Zero-Fake-Pass)
Execute every test layer sequentially and log results to `/tmp/odoo19_qa_a2z/02_master_qa_report.md`:

- **Layer A — Native Automated Suite (`odoo-bin --test-enable`):**
  - Run built-in Python/JS test suites for all custom modules:
    `python3 odoo-bin -c <odoo.conf> -d <qa_db_name> --test-enable --test-tags /<custom_module_1>,/<custom_module_2> --stop-after-init`
- **Layer B — Single-Role Exhaustive UI/RPC Sweep (Per Role in `01_role_matrix.md`):**
  - Test login, logout, password reset, and portal registration.
  - Traverse **100% of accessible menus, submenus, list/kanban/form/pivot/graph views, search filters, group-bys, action buttons, wizards, smart buttons, and PDF/QWeb prints (`wkhtmltopdf`)** across both `base`/official modules and `custom_addons/`.
  - Checkpoints: Save progress every 20 actions so browser/session timeouts never lose state.
- **Layer C — Cross-Role End-to-End Business Chains (Multi-User Handoffs):**
  1. **Setup & Master Data (`ROLE_01`):** Company/Branch setup, BDT (`l10n_bd`), Warehouse multi-step routes, Product with Variants + Unique Serial Number + FIFO Perpetual Valuation.
  2. **Procure-to-Pay, Landed Cost & Vendor Refunds (`ROLE_03` -> `ROLE_04` -> `ROLE_02`):** Create PO -> Receive partial + Backorder & Product Return -> Create Vendor Refund (Credit Note) + Positive Bank Statement Reconciliation & Un-reconciliation test -> Add Service Landed Cost (`By Quantity`) on Vendor Bill -> Compute & Validate Landed Cost -> Register Payment -> Reconcile Bank Statement -> Verify General Ledger (`Stock Valuation`, `Outstanding Payments`, `Account Payable`).
  3. **Order-to-Cash, Multi-Step Warehouse & Replenishment (`ROLE_05` -> `ROLE_04` -> `ROLE_02`):** Configure 2-step/3-step warehouse routes, Internal Branch Transfer, Scrap operation, and MTO Auto-Reordering Rule -> Create Quotation -> Confirm SO -> Trigger MTO/Reordering -> Validate Delivery -> Create Regular Invoice -> Register Payment & Reconcile Bank Statement -> Verify Profit & Loss & Balance Sheet.
  4. **Make-to-Stock / MRP (`ROLE_06` -> `ROLE_04`):** Create Parts & Finished Good -> Define BOM -> Confirm MO -> Generate Unique Serials & `Produce All` -> Verify on-hand stock (`stock.quant`) & valuation entries.
  5. **Hire-to-Retire, Expenses & Payroll (`ROLE_07` -> `ROLE_01`):** Create Employee + linked User -> Log Attendance -> Allocate & Approve Paid Time Off (verify balance deduction) -> Submit & Approve Employee Expense (`hr.expense`) -> Configure Salary Rules (`Basic 60%` + `House Rent 40%`) & Structure -> Compute & Confirm Payslip -> Print Payslip PDF & verify salary journal entry.
  6. **Fixed Assets Full Lifecycle (`ROLE_02`):** Create Asset Category (Linear, 24 entries, Prorata Temporis) -> Create Asset manually & from Vendor Bill -> Compute Depreciation & Confirm -> Run scheduled depreciation entry -> Test Asset Disposal/Sell -> Verify Depreciation Board & GL entries.
  7. **Custom Addons, Crons & API Endpoints (`ROLE_08`):** Execute every custom workflow, `@api.onchange`, `@api.constrains` negative validation, `ir.cron` scheduled action (`method_direct_trigger()`), custom `@http.route` JSON/HTTP endpoints, and QWeb reports in `custom_addons/`.
- **Layer D — Red Team & OWASP Security Audit:**
  - **RBAC & Privilege Escalation:** Attempt direct URL (`/web#model=...`) and JSON-RPC (`call_kw`) reads/writes/deletes across unauthorized models and restricted buttons for every non-admin role.
  - **IDOR & Portal Isolation:** With `ROLE_09_PORTAL`, tamper with record IDs in `/my/orders/<id>`, `/my/invoices/<id>`, and custom portal endpoints to verify cross-customer isolation.
  - **Multi-Company / Branch Leakage:** Verify users restricted to Company A / Branch 1 cannot read or mutate Company B / Branch 2 records.
  - **Input & Injection Hygiene:** Test XSS payloads, SQLi strings, invalid negative quantities, and duplicate serial numbers on custom forms and QWeb controllers.
- **Zero-Fake-Pass & Data-Integrity Oracle:**
  1. **Log & Console Gate:** Tail `logfile` continuously. Any Python `Traceback`, `ERROR`, `WARNING` (access/ORM/deprecated field), QWeb rendering failure, HTTP 500, or browser JS console error marks the test case **FAIL**.
  2. **Accounting & Stock Invariant Gate:** After Layer C completes, run an ORM/SQL check on `<qa_db_name>` verifying:
     - `ROUND(SUM(debit) - SUM(credit), 2) == 0` across all posted `account.move.line` records.
     - No orphan `stock.move` in `confirmed`/`assigned` state for completed orders, and `stock.quant` quantities match `stock.valuation.layer` totals for FIFO perpetual products.

#### 4. Git Baseline & Atomic Custom-Addon Remediation Loop
1. Commit any QA test scaffolding on a dedicated branch (`qa/a2z-erp-audit`), never directly on `production`:
   `git checkout -b qa/a2z-erp-audit && git add custom_addons/ && git commit -m "test(qa): add A-to-Z ERP audit fixtures"`
2. For each `FAIL` in `/tmp/odoo19_qa_a2z/02_master_qa_report.md`:
   - Isolate root cause (Python ORM/business logic, XML view inheritance, `ir.model.access.csv`, `ir.rule`, QWeb template, or `__manifest__.py` depends).
   - Patch **only** inside `custom_addons/`.
   - Upgrade affected custom module via CLI:
     `python3 odoo-bin -c <odoo.conf> -d <qa_db_name> -u <custom_module> --stop-after-init`
   - Restart QA Odoo instance, re-run the failed test + negative RBAC check, and commit atomically:
     `git commit -m "fix(<custom_module>): <concise_root_cause_fix>"`

#### 5. Final Full Regression & Production Release Gate
- Re-run Layers A, B, C, and D from start to finish on a fresh clone of the DB to confirm 100% `PASS` with zero server tracebacks.
- Merge `qa/a2z-erp-audit` into `production` only after full sign-off:
  `git checkout production && git merge --no-ff qa/a2z-erp-audit -m "chore(release): pass A-to-Z Odoo 19 ERP QA suite" && git push origin production`
- Clean up temporary QA artifacts after sign-off: drop the QA database (`dropdb <qa_db_name>`) and remove its cloned filestore (`rm -rf <data_dir>/filestore/<qa_db_name>`).
