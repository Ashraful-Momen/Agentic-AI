### Step A: Adversarial & Pre-Mortem Audit (Previous Single-Role Prompt vs. A-to-Z ERP Requirements)

| Severity | Location | Vulnerability / Flaw | Root Cause |
| --- | --- | --- | --- |
| 🔴 **Critical** | Scope & Role Architecture | **Single-Role Isolation Blindness** | Testing one user at a time misses cross-role handoffs (e.g., Employee submits Leave $\rightarrow$ HR Officer approves; PO created $\rightarrow$ Warehouse receives $\rightarrow$ Accountant reconciles).

 |
| 🔴 **Critical** | Module Discovery & Dependency Graph | **Static Module List vs. Dynamic `addons_path**` | Hardcoding module names skips custom modules in `custom_addons` (`hospital`, `library`, `employee`, `school`, `invoice_extension`, `smart_proparties_erp`) or newly installed OCA/third-party modules.

 |
| 🔴 **Critical** | Database & State Mutation | **Unisolated Production/Dev DB Corruption** | Running A-to-Z destructive tests (confirming invoices, validating stock moves, posting journal entries, running payroll) directly on a working DB pollutes accounting ledgers and sequences without a snapshot/rollback boundary. |
| 🟡 **Major** | Pre-Mortem & Resource Bounds | **Unbounded UI/Browser Crawl & OOM/Timeout** | Crawling every menu, wizard, and report sequentially without worker/RAM limits or checkpointing risks Chrome/Playwright OOM kills or `limit_time_cpu` / `limit_time_real` timeouts on heavy QWeb PDFs (`wkhtmltopdf`).

 |
| 🟡 **Major** | Red Team / Security Surface | **Missing Multi-Company, Branch & OWASP Web Checks** | Previous prompt only checked basic `AccessError`; it omitted multi-company/branch data leakage (`allowed_company_ids`), IDOR on `/my/orders/<id>` portal routes, and CSRF/XSS on custom QWeb controllers.

 |
| 🟢 **Minor** | Automated Test Runner Integration | **Ignoring Native `odoo-bin --test-enable**` | Relying solely on UI/CLI shell flows skips Odoo's built-in Python `TransactionCase` / `HttpCase` unit & tour tests for custom modules. |

---

### Step B: Strict Diff — Enhanced A-to-Z Odoo 19 Full-Stack & Security QA Prompt

#### Before (Previous Single-Role Prompt Summary)

```text
### ODOO 19 CLI & SINGLE-ROLE E2E QA / REMEDIATION PROTOCOL
- Tested only 1 <TARGET_ROLE> at a time.
- Relied on static module list.
- No DB backup/clone isolation before destructive accounting/stock tests.
- No cross-role handoff chains (Procure-to-Pay, Order-to-Cash, Hire-to-Retire).
- No native `odoo-bin --test-enable` or multi-company/branch boundary verification.

```

#### After (Paste-Ready A-to-Z Full ERP Master Prompt)

```text
### ODOO 19 A-TO-Z FULL ERP QA, RED TEAM AUDIT & REMEDIATION PROTOCOL

#### 0. Environment, Addon Tiers & Blast-Radius Isolation (Strict Rules)
- **Project Root:** `/home/ashraful/Revision-Codes/Odoo19/practise_1/odoo`
- **Odoo 3-Tier Addon Architecture (DO NOT VIOLATE):**
  1. **Core Addons (`odoo/odoo/addons` — READ-ONLY):** `base`, `web`, `bus`, ORM, `ir.model.access`, `ir.rule`, `res.users`, `res.groups`[cite: 1].
  2. **Official Addons (`odoo/addons` — READ-ONLY):** `sale`, `purchase`, `stock`, `mrp`, `hr`, `hr_holidays`, `hr_expense`, `hr_attendance`, `account`, `contacts`, `website`, `point_of_sale`, `project`[cite: 1, 2].
  3. **Custom & Third-Party Addons (`custom_addons` & `thirdparty_addons` — ONLY EDITABLE ZONES):** All custom modules (e.g., `smart_proparties_erp`, `hospital`, `library`, `employee`, `school`, `invoice_extension`, etc.) plus third-party modules (`om_account_accountant`, `om_account_asset`, `account_reconcile_oca`, `hr_payroll_community`)[cite: 1, 2].
- **Strict Code Rule:** Never modify files inside `odoo/odoo/addons` or `odoo/addons`. Every bug fix, view patch, ACL (`ir.model.access.csv`), record rule (`ir.rule`), or controller fix MUST be implemented via clean inheritance in `custom_addons/`[cite: 1].
- **Database Blast-Radius Protection:** Before running any test, clone the target database into a dedicated QA database (`createdb -T <prod_or_dev_db> <qa_db_name>`) and run Odoo against `-d <qa_db_name>` with `--without-demo=False` (or controlled seed data) so accounting ledgers, stock valuations, and sequences in the primary DB remain untouched.
- **Git-Ignored QA Workspace:** Store all credentials, matrices, screenshots, and reports in `/tmp/odoo19_qa_a2z/` (verify `/tmp/odoo19_qa_a2z/` is outside the Git repo / listed in `.git/info/exclude` so secrets never enter Git).

#### 1. Dynamic Module & Dependency Discovery (Zero Omissions)
1. Parse `odoo.conf` to extract exact `addons_path`, `http_port`, `workers`, `limit_memory_hard`, and `logfile`.
2. Query `ir.module.module` via Odoo CLI shell (`python3 odoo-bin shell -c <odoo.conf> -d <qa_db_name> --no-http`) to list **every installed module** grouped by tier (`core`, `official`, `thirdparty`, `custom`), plus all active `res.company` and branch records[cite: 1, 2].
3. Generate `/tmp/odoo19_qa_a2z/00_system_inventory.md` mapping:
   - Every custom module in `custom_addons/` (`__manifest__.py` dependencies, models, menus, views, controllers, wizards, cron jobs, QWeb reports).
   - Every base/official/third-party module active in the DB (`l10n_bd` BDT currency, `account`, `om_account_accountant`, `om_account_asset`, `account_reconcile_oca`, `sale`, `purchase`, `stock`, `mrp`, `hr`, `hr_holidays`, `hr_expense`, `hr_attendance`, `hr_payroll_community`, `portal`)[cite: 2].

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
  - Traverse **100% of accessible menus, submenus, list/kanban/form/pivot/graph views, search filters, group-bys, action buttons, wizards, smart buttons, and PDF/QWeb prints (`wkhtmltopdf`)** across both `base`/official modules and `custom_addons/`[cite: 1, 2].
  - Checkpoints: Save progress every 20 actions so browser/session timeouts never lose state.
- **Layer C — Cross-Role End-to-End Business Chains (Multi-User Handoffs):**
  1. **Setup & Master Data (`ROLE_01`):** Company/Branch setup, BDT (`l10n_bd`), Warehouse multi-step routes, Product with Variants + Unique Serial Number + FIFO Perpetual Valuation[cite: 2].
  2. **Procure-to-Pay + Landed Cost (`ROLE_03` $\rightarrow$ `ROLE_04` $\rightarrow$ `ROLE_02`):** Create PO $\rightarrow$ Receive partial + Backorder & Return $\rightarrow$ Add Service Landed Cost (`By Quantity`) on Vendor Bill $\rightarrow$ Compute & Validate Landed Cost $\rightarrow$ Register Payment $\rightarrow$ Create Bank Statement & Reconcile $\rightarrow$ Verify General Ledger (`Stock Valuation`, `Outstanding Payments`, `Account Payable`)[cite: 2].
  3. **Order-to-Cash (`ROLE_05` $\rightarrow$ `ROLE_04` $\rightarrow$ `ROLE_02`):** Create Quotation $\rightarrow$ Confirm SO $\rightarrow$ Validate Delivery Order $\rightarrow$ Create Regular Invoice $\rightarrow$ Register Payment & Reconcile Bank Statement $\rightarrow$ Verify Profit & Loss report[cite: 2].
  4. **Make-to-Stock / MRP (`ROLE_06` $\rightarrow$ `ROLE_04`):** Create Parts & Finished Good $\rightarrow$ Define BOM $\rightarrow$ Confirm MO $\rightarrow$ Generate Serials & `Produce All` $\rightarrow$ Verify on-hand stock & accounting entries[cite: 2].
  5. **Hire-to-Retire & Payroll (`ROLE_07` $\rightarrow$ `ROLE_01`):** Create Employee + linked User $\rightarrow$ Log Attendance $\rightarrow$ Allocate & Approve Paid Time Off $\rightarrow$ Configure Salary Rules (`Basic 60%` + `House Rent 40%`) & Structure $\rightarrow$ Compute & Confirm Payslip $\rightarrow$ Print Payslip PDF & verify salary journal entry[cite: 2].
  6. **Fixed Assets Lifecycle (`ROLE_02`):** Create Asset Category (Linear, 24 entries) $\rightarrow$ Create Asset manually & from Vendor Bill $\rightarrow$ Compute Depreciation & Confirm $\rightarrow$ Verify Depreciation Board & Journal Entries[cite: 2].
  7. **Custom Addons A-to-Z (`ROLE_08`):** Execute every custom workflow, state transition, computed field, constraint, and report in `custom_addons/`.
- **Layer D — Red Team & OWASP Security Audit:**
  - **RBAC & Privilege Escalation:** Attempt direct URL (`/web#model=...`) and JSON-RPC (`call_kw`) reads/writes/deletes across unauthorized models and restricted buttons for every non-admin role.
  - **IDOR & Portal Isolation:** With `ROLE_09_PORTAL`, tamper with record IDs in `/my/orders/<id>`, `/my/invoices/<id>`, and custom portal endpoints to verify cross-customer isolation.
  - **Multi-Company / Branch Leakage:** Verify users restricted to Company A / Branch 1 cannot read or mutate Company B / Branch 2 records.
  - **Input & Injection Hygiene:** Test XSS payloads, SQLi strings, invalid negative quantities, and duplicate serial numbers on custom forms and QWeb controllers.
- **Zero-Fake-Pass Oracle:** Tail `logfile` continuously. Any Python `Traceback`, `ERROR`, `WARNING` (access/ORM), QWeb rendering failure, HTTP 500, or browser JS console error marks the test case **FAIL**—even if the UI renders.

#### 4. Git Baseline & Atomic Custom-Addon Remediation Loop
1. Commit any QA test scaffolding on a dedicated branch (`qa/a2z-erp-audit`), never directly on `production`:
   `git checkout -b qa/a2z-erp-audit && git add custom_addons/ && git commit -m "test(qa): add A-to-Z ERP audit fixtures"`
2. For each `FAIL` in `/tmp/odoo19_qa_a2z/02_master_qa_report.md`:
   - Isolate root cause (Python ORM/business logic, XML view inheritance, `ir.model.access.csv`, `ir.rule`, QWeb template, or `__manifest__.py` depends).
   - Patch **only** inside `custom_addons/`[cite: 1].
   - Upgrade affected custom module via CLI:
     `python3 odoo-bin -c <odoo.conf> -d <qa_db_name> -u <custom_module> --stop-after-init`
   - Restart Odoo, re-run the failed test + negative RBAC check, and commit atomically:
     `git commit -m "fix(<custom_module>): <concise_root_cause_fix>"`

#### 5. Final Full Regression & Production Release Gate
- Re-run Layers A, B, C, and D from start to finish on a fresh clone of the DB to confirm 100% `PASS` with zero server tracebacks.
- Merge `qa/a2z-erp-audit` into `production` only after full sign-off:
  `git checkout production && git merge --no-ff qa/a2z-erp-audit -m "chore(release): pass A-to-Z Odoo 19 ERP QA suite" && git push origin production`
- Drop the temporary QA database (`dropdb <qa_db_name>`) once verified.

```

---

### Why This Covers Every Gap (A-to-Z)

* **Dynamic Discovery Over Hardcoding:** Queries `ir.module.module` and scans `custom_addons/` directly so every custom module you build (`hospital`, `library`, `school`, `smart_proparties_erp`, etc.) plus every core/official dependency (`base`, `web`, `sale`, `purchase`, `stock`, `mrp`, `hr`, `account`, `om_account_asset`) is automatically inventoried and tested.


* **True Cross-Role Business Chains:** Bridges the handoffs between roles (`Purchase $\rightarrow$ Inventory $\rightarrow$ Accounting`, `Sales $\rightarrow$ Inventory $\rightarrow$ Accounting`, `MRP`, `HRM/Payroll`, `Fixed Assets`) instead of testing isolated clicks.


* **DB Isolation (`createdb -T`):** Prevents destructive financial/inventory QA runs from corrupting your main development or production PostgreSQL database.
* **4-Layer Verification:** Combines native `odoo-bin --test-enable`, exhaustive UI/RPC traversal, cross-role workflows, and Red Team OWASP/RBAC/IDOR checks under a strict server-log oracle.
