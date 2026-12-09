# frappe-bench workspace: context for Claude

Handoff written 2026-12-07 from an earlier learning session (held in `D:\erpnext` on Windows).

## Who I'm helping and how
- A developer whose organisation will **customize ERPNext for clients**. New to Frappe/ERPNext and learning it end to end.
- **Teaching style they asked for:** simple words, concrete examples, **one small part at a time**, then wait for "next". No long boring docs in chat. When they're confused, answer **short and to the point** first.
- Analogies that worked: **Frappe = Android, ERPNext = WhatsApp** (an app on it); **bench** = the CLI tool, **frappe-bench** = this workspace folder. For business flows: the "Comfort Chairs gets an order for 10 chairs" story.
- Always point to real files with line numbers, and verify them in THIS bench (v16) before citing.

## What this workspace is
- Made by `bench init`. Since 2026-12-09 the folder is a git repo that tracks **only our own files** (CLAUDE.md, Procfile, patches.txt, config/redis_*.conf, .gitignore). `.gitignore` excludes `apps/`, `sites/` (DB passwords, keys, backups), `env/`, `logs/` and `chromium/`: never commit those. Remote `origin` = github.com/DEVnitishOfficial/ERPNext_exploration (the user's personal account, a **public** repo). Repo-level identity: user `nitish`; push from WSL with the SSH key `~/.ssh/id_ed25519_github_personal` (set in `core.sshCommand`), not with the work account `gh` is logged into on Windows. The app code repos are inside `apps/`:
  - `apps/frappe`: github.com/frappe/frappe, branch `version-16` (16.63.2)
  - `apps/erpnext`: github.com/frappe/erpnext, branch `version-16` (16.62.0)
  - Both are **shallow clones**, and the git remote is named **`upstream`** (not origin).
- Sites (2026-12-08: two sites, routed by hostname; `default_site` was removed from common_site_config, so `http://localhost:8000` no longer opens a site and every bench command needs `--site`; `bench use erpnext.localhost` restores the old setup):
  - `erpnext.localhost` (`developer_mode: 1`) at http://erpnext.localhost:8000. Setup wizard done; company "D.N.O furniture manufacturing".
  - `comfortchairs.localhost` at http://comfortchairs.localhost:8000. Created 2026-12-08 for the multi-tenancy demo, with frappe and erpnext installed and the scheduler enabled. Setup wizard not done yet. Administrator password `admin`.
  - Local credentials: `/mnt/d/frappe-setup/DAILY-START.md`. Windows tools (PowerShell, .NET) can't resolve `*.localhost`; browsers can, and curl inside WSL can with `-H "Host: <site>"`.
- Stack: Ubuntu 24.04 on WSL2, Python 3.14 (uv), Node 24 (nvm), MariaDB 11.8 (systemd service), Redis 7 (bench starts its own on ports 13000/11000).
- `bench start` runs the Procfile: redis_cache, redis_queue, web (`bench serve` :8000), socketio (:9000), watch, schedule, worker.
- Email: default outgoing Email Account is a Gmail test account. In v16, "Default Outgoing" is on the **Outgoing tab** of the Email Account form.
- The setup scripts and team README are on Windows at `D:\frappe-setup` (`/mnt/d/frappe-setup`). Both scripts were fixed and pass `bash -n` (2026-12-07). Still open: the folder isn't a git repo yet, and the README Step 0 URL has a `<your-org>` placeholder.
- `D:\erpnext` (`/mnt/d/erpnext`) is a separate full clone of ERPNext on **`develop`** (v17-dev). It is NOT what runs here. Code locations differ: e.g. `selling/doctype/sales_order/mapper.py` exists only on develop. In v16, `make_delivery_note` is at `sales_order.py:1439`.

## Rules taught so far
- Don't do real work in `apps/frappe` or `apps/erpnext`: `bench update` overwrites them and you can't push upstream. Client customizations go in **our own custom app** (`bench new-app`), plus no-code Customize Form / fixtures.
- What gets deployed is apps (git repos) plus site data (backup/restore), not this folder.

## Learning progress
Done: (1) what/why/who; (2) features via one order flow, masters vs transactions, Draft→Submit→Cancel/Amend, "Create" button mapping; (3) tech stack, the DocType 3-file pattern (.json/.py/.js), controller inheritance `SalesOrder → SellingController → StockController → AccountsController → TransactionBase`, `@frappe.whitelist` + `/api/method/<dotted.path>`, hooks.py `doc_events`/`scheduler_events`; (4) ways to try it; (5) this local setup, plus email configuration.

**Next, in this workspace:** the **Auth deep dive**, then **onboarding** (setup wizard), then the **buying flow**, then the **selling flow**, all in the code. Later: code delivery (CI in `.github/workflows`, frappe_docker, Frappe Cloud, production with nginx/gunicorn/supervisor) and customizing the right way (custom app, hooks, fixtures).

## Starting points (verified in this bench)
- **Auth:** `apps/frappe/frappe/auth.py` (`HTTPRequest` :33, `LoginManager` :126, `authenticate` :268, `check_password` :322, `make_session` :235, `validate_auth` :641, `validate_oauth` :667, `validate_auth_via_api_keys` :707); `frappe/sessions.py` (`Session` :248, `clear_sessions` :52); `frappe/handler.py` (`execute_cmd` :68, `logout` :117); `frappe/www/login.py` + `login.html`; `frappe/twofactor.py`; `frappe/rate_limiter.py`; `frappe/oauth.py`; `frappe/core/doctype/user/user.py`.
- **Permissions:** `frappe/permissions.py` (`has_permission` :81, `get_role_permissions` :284, `has_user_permission` :353); DocTypes `role`, `docperm`, `user_permission` under `frappe/core/doctype/`.
- **Onboarding:** `apps/frappe/frappe/desk/page/setup_wizard/`, `apps/erpnext/erpnext/setup/setup_wizard/`, `frappe/desk/doctype/module_onboarding/`.
- **Buying / selling:** `apps/erpnext/erpnext/buying/doctype/purchase_order/`, `apps/erpnext/erpnext/selling/doctype/sales_order/` (`SalesOrder` :80, `validate` :286, `on_submit` :576), `apps/erpnext/erpnext/controllers/buying_controller.py`, `selling_controller.py`, `apps/erpnext/erpnext/hooks.py`.
- A quick live check of login from earlier: `POST /api/method/login` with `{"usr","pwd"}` returns `"Logged In"` and sets the `sid` cookie.
