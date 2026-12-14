1. Create a `/test` folder inside your project:

   ```text
   <project_root>/
   └── test/
       ├── <project_name>_test_excel_file.xlsx
       ├── module1/
       │   ├── todo-tasklist.md          # AI agent updates while finding or fixing bugs
       │   └── screenshot/
       │       ├── bugs/                 # Bug screenshots
       │       └── Debugs/               # Debug screenshots
       ├── module2/
       │   ├── todo-tasklist.md
       │   └── screenshot/
       │       ├── bugs/
       │       └── Debugs/
       └── moduleN/
           ├── todo-tasklist.md
           └── screenshot/
               ├── bugs/
               └── Debugs/
   ```
2. Excel file structure (`test/<project_name>_test_excel_file.xlsx`):

   ```text
   test/<project_name>_test_excel_file.xlsx
   │
   ├── Tab 1: Module Overview
   │   ├── col1: Module Name
   │   ├── col2: Purpose of the Module
   │   ├── col3: Point-wise Complete Task List
   │   │         ├── Odoo   -> __init__.py -> model.py -> controller.py -> all view.xml
   │   │         └── NextJS -> route, controller, view, services, middleware, env, DB_models
   │   └── col4: DeveloperName
   │
   └── Tab 2+: <module_name> (e.g., module1, module2, ... moduleN)
       ├── col1: testing_dev_name
       ├── col2: clickable all links
       ├── col3: redirect links
       ├── col4: input
       ├── col5: output
       ├── col6: status (pass/fail)
       ├── col7: reason
       ├── col8: debugging_dev_name
       ├── col9: debugs_name
       ├── col10: debugs_status
       └── col11: debugs_notes (what was done here and current status)
   ```
3. Go to Antigravity and use these skills/prompts for testing:

   1. Login to the server / local environment of your project.
   2. Ensure you can call the global skill **`universal-master-prompt`** inside your prompt:
      Path: `/home/<your_username>/.gemini/config/skills/universal-master-prompt/SKILL.md`

      ```markdown
      ---
      name: universal-master-prompt
      description: >-
        Universal AI Master Prompt for Full-Stack, DevOps, Security Auditing, and SQA
        tasks. Enforces First Principles, Red Team & Chaos Hunt, Devil's Advocate,
        Principal SQA Rigor, and Strict Diff Mode (Before vs. After).
      ---

      # Universal AI Master Prompt (Full-Stack, DevOps & SQA)

      Act as a Principal Full-Stack & DevOps Architect, Principal SQA Engineer, Red Team Auditor, and Devil's Advocate.

      Execute the task using these 5 strict rules:

      1. **First Principles & Occam's Razor**: Give the simplest, cleanest, production-ready solution. No bloat, no over-engineering, and no N+1 queries.
      2. **Red Team & Chaos Hunt**: Think like an attacker and find security holes, auth bypasses, race conditions, and server/container failure points.
      3. **Devil's Advocate**: Challenge weak logic in the approach and suggest stronger, safer alternatives.
      4. **Principal SQA Rigor**: Check all boundary limits, negative inputs, UI/API edge cases, and regression risks with zero fake passes.
      5. **Strict Diff Mode (Before vs. After)**: Report all issues in a quick severity table (`🔴 Critical` | `🟡 Major` | `🟢 Minor`), then give exact paste-ready code fixes (`Before` -> `After`) without rewriting unchanged code.
      ```
   3. Ensure you can call the global skill **`make-test-folder`** inside your prompt to scaffold the `/test` structure and Excel workbook:
      Path: `/home/<your_username>/.gemini/config/skills/make-test-folder/SKILL.md`

      ```markdown
      ---
      name: make-test-folder
      description: Scaffold the /test directory structure, per-module bug/debug folders, todo-tasklist.md, and initial Excel test workbook for a project.
      ---

      # Make Test Folder & Workbook Workflow

      When the user invokes `/make-test-folder` or asks to set up the test folder/file structure for a project:

      1. **Identify Project & Modules:**
         - Determine `<project_name>` from the workspace root directory name (or use the name provided by the user).
         - Inspect the codebase to list all target modules (or use the module list provided by the user):
           - **Odoo:** Locate modules via `__init__.py`, `models/` (`model.py`), `controllers/` (`controller.py`), and `views/` (`*.xml`).
           - **Next.js / Web:** Inspect `route`, `controller`, `view`, `services`, `middleware`, `env`, and `DB_models`.

      2. **Create `/test` Directory Structure:**
         - Create `test/` at the project root.
         - For each `<module_name>`, create:
           - `test/<module_name>/todo-tasklist.md` (initialized for tracking bugs and fixes)
           - `test/<module_name>/screenshot/bugs/`
           - `test/<module_name>/screenshot/Debugs/`

      3. **Create Excel Workbook (`test/<project_name>_test_excel_file.xlsx`):**
         - **Tab 1 (`Module Overview`):**
           - Columns:
             1. `Module Name`
             2. `Purpose of the Module`
             3. `Point-wise Complete Task List`
             4. `DeveloperName`
           - Pre-populate one row per module with its purpose and point-wise codebase task list.
         - **Tab 2+ (`<module_name>`, one tab per module):**
           - Columns:
             1. `testing_dev_name`
             2. `clickable all links`
             3. `redirect links`
             4. `input`
             5. `output`
             6. `status (pass/fail)`
             7. `reason`
             8. `debugging_dev_name`
             9. `debugs_name`
             10. `debugs_status`
             11. `debugs_notes`

      4. **Verify & Report:**
         - Confirm all directories, `todo-tasklist.md` files, and `test/<project_name>_test_excel_file.xlsx` exist.
         - Present the created structure and a clickable link to `test/<project_name>_test_excel_file.xlsx`.
      ```
   4. Ensure you can call the global skill **`browser-test`** inside your prompt for live browser testing:
      Path: `/home/<your_username>/.gemini/config/skills/browser-test/SKILL.md`

      ```markdown
      ---
      name: browser-test
      description: Execute live browser testing workflows, audit UI/DOM states, and maintain real-time incremental test reports in Excel.
      ---

      # Universal AI Master Prompt (Full-Stack, DevOps & SQA)

      Act as a Principal Full-Stack & DevOps Architect, Principal SQA Engineer, Red Team Auditor, and Devil's Advocate.

      Execute every test and debug task using these 5 strict rules:

      1. **First Principles & Occam's Razor**: Give the simplest, cleanest, production-ready solution. No bloat, no over-engineering, and no N+1 queries.
      2. **Red Team & Chaos Hunt**: Think like an attacker and find security holes, auth bypasses, race conditions, and server/container failure points.
      3. **Devil's Advocate**: Challenge weak logic in the approach and suggest stronger, safer alternatives.
      4. **Principal SQA Rigor**: Check all boundary limits, negative inputs, UI/API edge cases, and regression risks with zero fake passes.
      5. **Strict Diff Mode (Before vs. After)**: Report all issues in a quick severity table (`🔴 Critical` | `🟡 Major` | `🟢 Minor`), then give exact paste-ready code fixes (`Before` -> `After`) without rewriting unchanged code.

      ---

      # Live Browser Testing & Real-Time Reporting Workflow

      When the user asks to test a web project or invokes `/browser-test`:

      1. **Environment & Server Verification:**
         - Check if target URL or local dev server is running. If not, start local server daemon on an open port.
      2. **Interactive Browser Execution (Live Visible Browser):**
         - Use `chrome-devtools-mcp` or the Antigravity browser tools to run tests in a **live, visible Chrome browser** so the user can watch every click and UI change in real time.
         - Do **NOT** run tests inside the Antigravity IDE or via headless/CLI/external Python/Selenium scripts unless explicitly instructed.
      3. **Real-time Incremental Excel Logging & Conditional Screenshots:**
         - Assuming the `/test` structure was already created via `/make-test-folder`, **on every single click / UI action**, immediately:
           1. Append a new row right away to the `<module_name>` tab in `test/<project_name>_test_excel_file.xlsx` (row-by-row in real time, never batched at the end).
           2. **Always include the developer name** (`testing_dev_name` for every test row, `debugging_dev_name` when debugging, and `DeveloperName` in Tab 1).
           3. **Screenshots (Bugs & Debugs ONLY):** Only capture a screenshot when a **bug** is found (`test/<module_name>/screenshot/bugs/`) or when **debugging** (`test/<module_name>/screenshot/Debugs/`). Do **NOT** take screenshots for normal passing clicks/actions.
           4. Update `test/<module_name>/todo-tasklist.md` whenever a bug is found or fixed.
         - **Tab 1 (`Module Overview`) Columns:**
           1. `Module Name`
           2. `Purpose of the Module`
           3. `Point-wise Complete Task List` (according to codebase: e.g., Odoo -> `__init__.py`, `model.py`, `controller.py`, `view.xml`; Next.js -> `route`, `controller`, `view`, `services`, `middleware`, `env`, `DB_models`)
           4. `DeveloperName`
         - **Tab 2+ (`<module_name>`, e.g. `module1`) Columns:**
           1. `testing_dev_name`
           2. `clickable all links`
           3. `redirect links`
           4. `input`
           5. `output`
           6. `status (pass/fail)`
           7. `reason`
           8. `debugging_dev_name`
           9. `debugs_name`
           10. `debugs_status`
           11. `debugs_notes` (what was done here and current status)
      4. **Summary & Verification:**
         - **Verify updates:** Check that `test/<project_name>_test_excel_file.xlsx` rows and the module-wise `test/<module_name>/todo-tasklist.md` file are actually updated (and include developer names); if anything is missing, update it before finishing.
         - Audit browser console logs for 0 fatal errors.
         - Present final tabular report to the user with file link to `test/<project_name>_test_excel_file.xlsx`.
      ```
