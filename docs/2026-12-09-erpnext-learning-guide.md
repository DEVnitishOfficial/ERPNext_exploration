# ERPNext and Frappe: what we have learned so far

**What this is:** everything we explored in the ERPNext codebase so far. That covers setup, architecture, DocTypes, login, onboarding, APIs, buying and selling, and how we will build our own product with a Next.js frontend and Docker. Read it top to bottom once. After that, use it as a reference.

**Version:** everything was checked on **Frappe v16.63.2** and **ERPNext v16.62.0** (branch `version-16`), running locally.

**How to read code references:** paths start from the bench folder (`~/frappe-bench`). For example, `apps/frappe/frappe/auth.py:135` means line 135 of that file. In other versions the line numbers move, so search for the function name instead.

---

## Contents

1. [The big picture](#1-the-big-picture)
2. [Our local setup and what `bench start` runs](#2-our-local-setup-and-what-bench-start-runs)
3. [Folder structure of a bench](#3-folder-structure-of-a-bench)
4. [Architecture and multi-tenancy](#4-architecture-and-multi-tenancy)
5. [DocType: the building block](#5-doctype-the-building-block)
6. [Developer mode vs production: who writes code?](#6-developer-mode-vs-production-who-writes-code)
7. [How one request travels through the code](#7-how-one-request-travels-through-the-code)
8. [Login and authentication](#8-login-and-authentication)
9. [Onboarding: the setup wizard](#9-onboarding-the-setup-wizard)
10. [The APIs](#10-the-apis)
11. [Buying and selling flows](#11-buying-and-selling-flows)
12. [Modules: can we keep only Buying and Selling?](#12-modules-can-we-keep-only-buying-and-selling)
13. [Our product: a Next.js frontend on ERPNext](#13-our-product-a-nextjs-frontend-on-erpnext)
14. [Docker: folder structure for dev and production](#14-docker-folder-structure-for-dev-and-production)
15. [Frappe Cloud](#15-frappe-cloud)
16. [Team rules](#16-team-rules)
17. [Glossary](#17-glossary)
18. [What's next](#18-whats-next)

---

## 1. The big picture

**ERPNext** is open-source business software. It handles buying, selling, stock, accounting, manufacturing, projects and more. It is built on the **Frappe framework**.

**Analogy:** Frappe is like Android, and ERPNext is like WhatsApp. Frappe provides the base: database, login, permissions, REST API and the admin screens. ERPNext is one app that runs on that base. We can build our own app on the same base.

| Word | Meaning |
| --- | --- |
| **Frappe** | The framework (Python on the server, JavaScript in the browser) |
| **ERPNext** | A business app built on Frappe |
| **bench** | The command-line tool that installs, runs and updates everything |
| **frappe-bench** | The folder that `bench init` creates. It holds the apps and the sites |
| **app** | A git repo of code: `frappe`, `erpnext`, and later `our_app` |
| **site** | One customer's data: its own database, settings and uploaded files |

**Remember these two sentences:**
- **Apps are code. Sites are data.**
- **We never edit `frappe` or `erpnext`. Our changes go in our own app.**

**The story we use for examples.** Comfort Chairs is a furniture company, and it gets an order for 10 chairs. ERPNext records each step:

1. the quotation
2. the order
3. buying wood
4. the delivery
5. the invoice
6. the payment

Along the way it keeps stock and accounts correct automatically.

---

## 2. Our local setup and what `bench start` runs

Our machine is a Windows 11 laptop with **WSL2 (Ubuntu 24.04)**. ERPNext is installed with bench, and **no Docker** is used yet.

| Part | Version or detail |
| --- | --- |
| Frappe / ERPNext | v16.63.2 / v16.62.0 |
| Python / Node.js | 3.14 / 24 |
| MariaDB (database) | 11.8, an always-on Ubuntu service on port 3306 |
| Redis (cache and queue) | 7, started by bench on ports 13000 and 11000 |
| Sites | `erpnext.localhost` (developer mode on) and `comfortchairs.localhost` |

`bench start` reads the **Procfile** and starts 7 processes, with all their logs in one terminal:

| Process | What it does | Port |
| --- | --- | --- |
| `redis_cache` | Cache and login sessions | 13000 |
| `redis_queue` | Queue of background jobs; also carries live updates | 11000 |
| `web` | The Python web server: every page and every API call | 8000 |
| `socketio` | Node.js server that pushes live updates to the browser | 9000 |
| `watch` | Rebuilds JS/CSS when a file changes | – |
| `schedule` | A timer that queues scheduled jobs (daily, hourly…) | – |
| `worker` | Takes jobs off the queue and runs them | – |

MariaDB is **not** started by bench. It runs as a separate Ubuntu service.

**Example of the pieces working together:** you click "Email" on an invoice.
1. The mail is saved in the Email Queue table.
2. The scheduler queues the sending job (`frappe.email.queue.flush`, `apps/frappe/frappe/hooks.py:314`).
3. The worker sends the mail.

If `schedule` or `worker` isn't running, the mail stays "Not Sent".

**In production** there is no `bench start`. nginx, gunicorn and supervisor take its place, or Docker containers do (section 14).

---

## 3. Folder structure of a bench

```
~/frappe-bench/                       ← created by `bench init` (NOT a git repo)
├── apps/                             ← CODE. Each app is its own git repo
│   ├── frappe/                       ← the framework
│   └── erpnext/                      ← ERPNext
├── sites/                            ← DATA and config
│   ├── common_site_config.json       ← settings shared by all sites (Redis addresses…)
│   ├── apps.txt                      ← apps available in this bench
│   ├── assets/                       ← built JS and CSS
│   ├── erpnext.localhost/            ← one site
│   │   ├── site_config.json          ← its database name/password, developer_mode…
│   │   ├── public/files/             ← public uploads
│   │   ├── private/files/            ← private uploads
│   │   └── private/backups/          ← backups
│   └── comfortchairs.localhost/      ← another site
├── env/                              ← Python virtual environment
├── config/                           ← Redis config files
├── logs/                             ← log files
└── Procfile                          ← what `bench start` runs
```

Inside an app, code is grouped into **modules**, and each module holds **DocTypes**:

```
apps/erpnext/erpnext/
├── hooks.py                ← how the app plugs into Frappe (events, jobs, overrides)
├── modules.txt             ← the app's 21 modules
├── patches.txt             ← data migrations run by `bench migrate`
├── controllers/            ← shared base classes (selling_controller.py, buying_controller.py…)
├── selling/                ← a module
│   └── doctype/
│       └── sales_order/    ← a DocType
│           ├── sales_order.json
│           ├── sales_order.py
│           ├── sales_order.js
│           └── test_sales_order.py
├── buying/  stock/  accounts/  setup/  crm/  manufacturing/ …
```

**What gets deployed** is apps (git repos) plus site data (backup and restore), never this whole folder.

---

## 4. Architecture and multi-tenancy

```
+------------------------------------------------------------------------+
| Clients                                                                |
| Browser desk (/desk), website pages, API clients such as a Next.js UI  |
+------------------------------------------------------------------------+
                                    |  HTTP on port 8000, live updates on port 9000
                                    v
+------------------------------------------------------------------------+
| Frappe framework                                                       |
| Routing, login and sessions, permissions, ORM, REST API, desk UI       |
|                                                                        |
| +--------------------------------+  +--------------------------------+ |
| | ERPNext app                    |  | Our custom app (planned)       | |
| | Selling, Buying, Stock,        |  | Our changes: hooks, new        | |
| | Accounts and more              |  | DocTypes, APIs, fixtures       | |
| | 535 DocTypes                   |  |                                | |
| +--------------------------------+  +--------------------------------+ |
+------------------------------------------------------------------------+
                 |  SQL                                |  cache, sessions, jobs
                 v                                     v
+----------------------------------+  +----------------------------------+
| MariaDB                          |  | Redis                            |
| One database per site            |  | Cache and login sessions         |
| One table per DocType            |  | Job queue, live updates          |
+----------------------------------+  +----------------------------------+
```

### Multi-tenancy: one bench, many customers

- **One bench can serve many sites.** All sites share the same code, but each has **its own database, users, files and settings**.
- **The hostname picks the site.** Frappe reads the URL's hostname (or an `X-Frappe-Site-Name` header) and opens the matching folder in `sites/` (`apps/frappe/frappe/app.py:191`).
- **Example:**
  - `http://erpnext.localhost:8000` opens the database `_21773f1acdeb50f4`, where the company is "D.N.O furniture manufacturing".
  - `http://comfortchairs.localhost:8000` opens a **different** database, `_9eaca6068db4adf9`, with no company yet.
  - An unknown hostname gives a 404.
- **The catch:** if `default_site` is set in `common_site_config.json`, the dev server always opens that one site and ignores the hostname. We removed it so both sites work side by side.
- **Create a site:** `bench new-site comfortchairs.localhost --install-app erpnext`. Step-by-step notes are in `2026-12-08-how-to-create-a-new-site.md`.

---

## 5. DocType: the building block

A **DocType** defines one kind of record, such as Customer, Item or Sales Order. Each saved record is a **document**.
**Analogy:** a DocType is a spreadsheet's column layout, and each document is one row.

### The 3 files

| File | Job | Sales Order example |
| --- | --- | --- |
| `.json` | The definition: fields, child tables, naming, permissions | Fields such as `customer`, `delivery_date` and the `items` table |
| `.py` | Server rules: a controller class with event methods | `validate_delivery_date` blocks a delivery date before the order date (`sales_order.py:447`) |
| `.js` | Browser behaviour: field changes, extra buttons | Adds the **Create → Delivery Note** button (`sales_order.js:1086`) |

### What the `.json` gives us for free

- A database table named `tab` + the DocType name, such as `tabSales Order`
- A form and a list in the desk (`/desk/sales-order`)
- A REST API: create, read, update, delete (`/api/resource/Sales Order`)
- Role permissions, search and filters

### How the tables look

- Standard columns on every table: `name`, `owner`, `creation`, `modified`, `modified_by`, `idx`, `docstatus`.
- `docstatus`: **0 = Draft, 1 = Submitted, 2 = Cancelled**.
- **Child tables** (such as `tabSales Order Item`) point to their parent through the `parent`, `parenttype` and `parentfield` columns.
- **Single DocTypes** (settings such as Selling Settings) have no table of their own. Their values are rows in `tabSingles`.
- **Rule: only read the database directly, never write to it.** A direct write skips validation, skips the stock and accounting entries, and leaves stale cache.

### At runtime Frappe reads the database, not the `.json`

`frappe.get_meta("Sales Order")` loads the definition from the database tables (`tabDocType`, `tabDocField`). It then adds the **Custom Fields** and **Property Setters**, and caches the result (`apps/frappe/frappe/model/meta.py:68`, `:171-172`). That is why Customize Form changes work without touching any file.

### From DocType name to Python class

"Sales Order" becomes the module `erpnext.selling.doctype.sales_order.sales_order`, which contains the class `SalesOrder` (`apps/frappe/frappe/model/document.py:127`). A custom app can swap in its own class with the `override_doctype_class` hook (`document.py:138`).

### The order of events when you save, submit or cancel

From `apps/frappe/frappe/model/document.py:1712-1740` and `:1766-1781`:

| Action | Methods called, in order |
| --- | --- |
| **Save** | `before_validate` → `validate` → `before_save` → *(written to DB)* → `on_update` |
| **Submit** | `before_validate` → `validate` → `before_submit` → *(written)* → `on_update` → `on_submit` |
| **Cancel** | `before_cancel` → *(written)* → `on_cancel` |

**Example:** `SalesOrder.validate` (`sales_order.py:286`) checks things like the delivery date. `SalesOrder.on_submit` (`:576`) runs only once the order is submitted.

### Masters vs transactions

- **Masters** are things that exist: Customer, Supplier, Item, Warehouse, Price List, Company.
- **Transactions** are things that happen: Quotation, Sales Order, Delivery Note, Sales Invoice, Payment Entry.

Transactions are usually **submittable**:
- **Draft (0):** you can still edit it.
- **Submit (1):** locked; it now affects stock and accounts.
- **Cancel (2):** reverses those effects.
- **Amend:** makes an editable copy. For example, `SAL-ORD-2026-00001` becomes `SAL-ORD-2026-00001-1`, with `amended_from` pointing to the original (`apps/frappe/frappe/model/naming.py:572`).

---

## 6. Developer mode vs production: who writes code?

### In developer mode, saving a DocType in the browser writes code files

**Example from our own bench:** we created a test DocType called `testing` in the browser and picked the module "Communication". The banner said "Any change made here will be updated in code", and it was true. Frappe created:

```
apps/erpnext/erpnext/communication/doctype/testing/
├── __init__.py
├── testing.json      ← everything set in the form
├── testing.py        ← empty controller class
├── testing.js        ← empty form script
└── test_testing.py   ← empty test
```

It also created the table `tabtesting`. Because "Communication" is an **ERPNext** module, the files landed **inside ERPNext's repo**. That's the mistake to avoid: always pick a module of **our own app**.

**How it happens, step by step:**

| Step | Code |
| --- | --- |
| Save runs the DocType's own `on_update` | `apps/frappe/frappe/core/doctype/doctype/doctype.py:560` |
| Creates or alters the table | `doctype.py:567` |
| Exports only if **not custom** and **developer mode** is on | `doctype.py:579-584` |
| Writes `<name>.json` | `doctype.py:586` → `apps/frappe/frappe/modules/export_file.py:40-64` |
| The module decides the app folder | `apps/frappe/frappe/modules/utils.py:262`, `:335` |
| Creates `.py`, `.js` and test from templates | `doctype.py:944-952` → `modules/utils.py:362` |
| **Never overwrites** an existing `.py`/`.js`. Only the `.json` is rewritten on each save | `modules/utils.py:372-374` |

**Why it exists:** a database change stays on one site, but a file can travel through git. You design a DocType once on your laptop, commit it, and every site (staging, production, every client) gets the same table after `bench migrate`.

### In production (developer mode off), nothing writes code

Our `comfortchairs.localhost` behaves like production because developer mode is not set there.

| Production behaviour | Code |
| --- | --- |
| Standard DocType form is read-only; it points you to "Customize Form" | `apps/frappe/frappe/core/doctype/doctype/doctype.js:71-79` |
| Saving a standard DocType is blocked: "Not in Developer Mode!" | `doctype.py:356-365` |
| Exporting customizations is blocked | `apps/frappe/frappe/modules/utils.py:79-80` |

What a production admin **can** still do. All of it is stored in the database only, never in files:
- **Customize Form:** adds Custom Fields and Property Setters (`apps/frappe/frappe/custom/doctype/customize_form/customize_form.py:233`)
- **Custom DocTypes** (with "Custom?" ticked)
- **Client Scripts and Server Scripts**

⚠️ These live in **that one site's database**. They aren't in git, and other sites don't get them.

### How code reaches production: `bench migrate`

```
LAPTOP (dev mode)            GIT + CI                   SERVER (production)
UI/editor → files    →   commit our_app  →  build/deploy  →  bench migrate  →  database updated
```

`bench migrate` (`apps/frappe/frappe/migrate.py`):
1. Runs patches, then **reads every `doctype/*.json`** and updates the tables (`:148-153` → `apps/frappe/frappe/model/sync.py:65`). It only imports files that changed (`apps/frappe/frappe/modules/import_file.py:115-148`).
2. Imports **fixtures** from `our_app/fixtures/*.json` (`:180`).
3. Imports **customizations** from `<module>/custom/*.json` (`:189`).

**To ship Customize Form changes as code (do this in dev):**
- *Customize Form → Export Customizations* writes `our_app/<module>/custom/<doctype>.json` (`modules/utils.py:58-122`).
- Or: list them under `fixtures` in `our_app/hooks.py`, then run `bench --site <site> export-fixtures`.

| | Dev (`erpnext.localhost`) | Production (like `comfortchairs.localhost`) |
| --- | --- | --- |
| `developer_mode` | 1 | not set |
| Create or edit a standard DocType | ✅ writes files | ❌ blocked |
| Customize Form | ✅ and can export to files | ✅ database only |
| Where code comes from | you, or the UI generates it | git → deploy → `migrate` |

---

## 7. How one request travels through the code

Request: `GET /api/resource/Sales Order/SAL-ORD-2026-00001`

1. The web server calls `application()`, the entry point for **every** request (`apps/frappe/frappe/app.py:111`).
2. The site is picked from the hostname, and its database is connected (`app.py:190-215`).
3. The user is identified from the `sid` cookie or an API key header (`apps/frappe/frappe/auth.py:33`, `:641`).
4. Paths starting with `/api/` go to the REST router (`app.py:133` → `apps/frappe/frappe/api/v1.py:147-153`).
5. The Python class is found from the DocType name (`model/document.py:127`).
6. The field list is loaded (database + customizations) and cached (`model/meta.py:68`).
7. The row is read with SQL (`SELECT * FROM tabSales Order WHERE name=…`), then its child rows (`model/document.py:515`).
8. The read permission is checked (`model/document.py:636`).
9. The transaction is committed for POST, PUT and DELETE, then the JSON response is sent (`app.py:163` → `:441`).

ERPNext only supplies the DocType definition and its class. The request handling itself is all Frappe.

---

## 8. Login and authentication

### Terms first

- **Session:** the server's memory that "this browser is logged in as Priya".
- **`sid`:** the session ID cookie. The browser sends it on every request.
- **`LoginManager`:** the class that either **logs you in** or **resumes** your session.
- **CSRF token:** a secret value the desk sends with every change request, so that other websites can't make changes in your name.
- **API key + secret:** a username and password for programs. They are sent with every request, without any cookie.

### 8.1 What happens when you click "Continue" on `/login`

**Stage 1: the browser**

| Step | Code |
| --- | --- |
| `GET /login` builds the page; the button is at `login.html:46` | `apps/frappe/frappe/www/login.py:25` |
| The click runs the form's submit handler | `apps/frappe/frappe/templates/includes/login/login.js:16` |
| It builds `{cmd:"login", usr, pwd}`; empty fields stop here | `login.js:19-31` |
| `POST /api/method/login` | `login.js:32` → `apps/frappe/frappe/website/js/website.js:83-91` |

**Stage 2: the server**

| Step | Code |
| --- | --- |
| **Entry point** for every request | `app.py:111` |
| Picks the site, connects to its database, reads the form data, creates `HTTPRequest()` | `app.py:191`, `:202`, `:215`, `:218` |
| `HTTPRequest` runs `set_session` → `LoginManager()` | `auth.py:42`, `:84` |
| **The fork:** a login request goes to `login()`; any other request resumes its session | `auth.py:135-149` |
| `login()` runs the `before_login` hook, checks "password login disabled?", then calls `authenticate()` | `auth.py:151-158` |
| Finds the user by email (or username or mobile, if allowed) | `auth.py:280` → `apps/frappe/frappe/core/doctype/user/user.py:1004` |
| **Checks the password** against the hash in the `__Auth` table | `apps/frappe/frappe/utils/password.py:100-117` |
| On failure: counts the attempt, writes an Authentication Log, returns HTTP 401 | `auth.py:283-296`, `:330-336` |
| Runs 2FA if enabled, and forces a password reset if the password expired | `auth.py:161-170` |
| `post_login()`: `on_login` hook, IP and allowed-hours checks, then `make_session()` | `auth.py:175-182` |
| **Session created:** a random `sid`, saved as a **hash** in `tabSessions` and in Redis | `apps/frappe/frappe/sessions.py:301`, `:343-360` |
| Sets the `sid` cookie (HttpOnly) and other cookies; `message = "Logged In"`, plus `home_page` | `auth.py:195-230`, `:402` |
| The login was already done during request setup, so the handler skips `cmd == "login"` | `apps/frappe/frappe/handler.py:55` |
| Commits to the database and writes the `Set-Cookie` headers | `app.py:163`, `:289` |

**Stage 3: back in the browser**

| Step | Code |
| --- | --- |
| A 200 response with "Logged In" redirects to `home_page` (for example `/desk`) | `login.js:324-328` |
| A 401 response shows "Invalid credentials" | `login.js:381` |
| The next request sends the `sid` cookie, and `LoginManager` takes the **resume** branch | `auth.py:140-144` |

**Key insight:** login is not a normal API function. It happens **during request setup**, before any routing.

**See it yourself:** open DevTools → Network, tick **Preserve log** (shown as "Keep log" in some browsers), filter **Fetch/XHR**, then click Continue. You'll see `POST /api/method/login`:
- Payload: `usr` and `pwd`
- Response: `{"message":"Logged In", "home_page":…, "full_name":…}`
- `Set-Cookie: sid=…; HttpOnly`

**Try it from a terminal (inside WSL):**

```bash
# log in and save the cookie
curl -s -X POST http://localhost:8000/api/method/login -H "Host: erpnext.localhost" \
     -H "Content-Type: application/json" -d '{"usr":"Administrator","pwd":"<password>"}' -c /tmp/c.txt
# who am I?
curl -s http://localhost:8000/api/method/frappe.auth.get_logged_user -H "Host: erpnext.localhost" -b /tmp/c.txt
# → {"message":"Administrator"}
```

### 8.2 Passwords

- Passwords are **hashed** (pbkdf2_sha256 or argon2) and stored in the separate `__Auth` table, never in `tabUser` (`apps/frappe/frappe/utils/password.py:15`).
- A hash can't be turned back into the password. Login hashes what you typed and compares the two.

### 8.3 Failed logins and two-factor login (2FA)

- **Lockout:** System Settings → *Allow Consecutive Login Attempts* and *Allow Login After Fail* control it (`apps/frappe/frappe/auth.py:516-528`, class `LoginAttemptTracker` at `:542`).
- **2FA:** OTP App, SMS or Email (`apps/frappe/frappe/twofactor.py`: `should_run_2fa` `:66`, `authenticate_for_2factor` `:81`, `confirm_otp_token` `:144`). It applies only to **password login**, not to API keys.

### 8.4 Sessions: how you stay logged in

- **Every request** reads the `sid` cookie and looks it up: first in Redis, then in the `tabSessions` table. If it isn't found, you become **Guest** (`apps/frappe/frappe/sessions.py:362-393`).
- **Expiry is an idle timer.** System Settings → *Session Expiry*. Ours is `170:00` (hours:minutes); the code default is `240:00:00` (`sessions.py:560`).
- Each request refreshes the session's "last active" time, at most every 10 minutes (`sessions.py:448-460`).
- Expired sessions are cleaned up daily (`apps/frappe/frappe/hooks.py:346`).
- The database stores only a **hash** of the sid (`sessions.py:30`). A leaked database copy therefore can't be used to log in.

### 8.5 CSRF protection

- Change requests (POST, PUT, DELETE) from a logged-in browser must send the header `X-Frappe-CSRF-Token` (`apps/frappe/frappe/auth.py:86-102`).
- The token is created the first time the desk loads (`sessions.py:235-243`).
- **What we tested:** a POST without the token returned `400 CSRFTokenError`.
- API key requests don't need it, because they don't use cookies.

### 8.6 Logout

`POST /api/method/logout` deletes the session from Redis and the database and clears the cookies (`apps/frappe/frappe/handler.py:117`, `auth.py:375`).

### 8.7 Logging in without cookies: API keys and OAuth

`validate_auth()` (`auth.py:641`) reads the `Authorization` header:

| Header | Meaning | Code |
| --- | --- | --- |
| `token <api_key>:<api_secret>` | API key + secret | `auth.py:707` |
| `Basic base64(<api_key>:<api_secret>)` | Same keys, Basic format | `auth.py:707` |
| `Bearer <access_token>` | OAuth token | `auth.py:667` |
| other | Custom `auth_hooks` from an app | `auth.py:763` |

- **Generate keys:** User form → Settings → API Access → **Generate Keys**, or the API `generate_keys` (`user.py:1701`, System Manager only).
- The API **secret is encrypted**, because it must be readable again to compare. Passwords are **hashed**, because they never need to be read back.
- API-key requests are **stateless**: no session, no CSRF. Each request runs with that user's permissions.
- **OAuth:** Frappe can be the provider for other apps (`apps/frappe/frappe/integrations/oauth2.py`: `authorize` `:95`, `get_token` `:169`, `revoke_token` `:190`). "Social Login Key" is the opposite direction: logging in *with* Google and similar providers.

```bash
curl -s http://localhost:8000/api/resource/Customer -H "Host: erpnext.localhost" \
     -H "Authorization: token <api_key>:<api_secret>"
```

---

## 9. Onboarding: the setup wizard

**What it is:** the first screens after a new site's first login. It asks for language, country, currency, company name, fiscal year and so on, then builds the basic setup. `comfortchairs.localhost` hasn't run it yet, so you can try it there.

**The flow:**
1. The wizard screens collect answers, then call **`setup_complete(args)`** once (`apps/frappe/frappe/desk/page/setup_wizard/setup_wizard.py:78`).
2. Frappe saves the system settings and the first user (`setup_wizard.py:194`), then runs each app's setup stages (`:154`).
3. ERPNext registers its stages in `apps/erpnext/erpnext/hooks.py:103-104` → `get_setup_stages` (`apps/erpnext/erpnext/setup/setup_wizard/setup_wizard.py:12`):
   - `stage_fixtures` (`:74`): standard records
   - `setup_company` (`:78`): the Company and its chart of accounts
   - `setup_defaults` (`:82`): default settings

**Main arguments `setup_complete` expects:**

```json
{
  "language": "English", "country": "India", "timezone": "Asia/Kolkata", "currency": "INR",
  "full_name": "Priya Sharma", "email": "priya@comfortchairs.com", "password": "…",
  "company_name": "Comfort Chairs", "company_abbr": "CC",
  "chart_of_accounts": "Standard", "fy_start_date": "2026-04-01", "fy_end_date": "2027-03-31"
}
```

**Good to know:**
- The wizard's "which modules will you use?" checkboxes are **telemetry only**. They don't turn modules off (`apps/erpnext/erpnext/setup/setup_wizard/setup_wizard.py:56-69`).
- *Module Onboarding* (`apps/frappe/frappe/desk/doctype/module_onboarding/`) is a different thing: the "getting started" checklists inside the desk.
- **For our Next.js app:** we build our own wizard screens and call `setup_complete` once per new site.

---

## 10. The APIs

### Where APIs live

There is no single API file. APIs live in **two places**:

1. **The router** handles the generic APIs that every DocType gets:
   - v1: `/api/resource/<DocType>` (`apps/frappe/frappe/api/v1.py:147-153`)
   - v2: `/api/v2/document/<DocType>` (`apps/frappe/frappe/api/v2.py:306-331`)
2. **Functions marked `@frappe.whitelist()`** sit inside each app's `.py` files. **The file path becomes the URL:**

```
file:      apps/erpnext/erpnext/selling/doctype/sales_order/sales_order.py
function:  make_delivery_note
URL:       POST /api/method/erpnext.selling.doctype.sales_order.sales_order.make_delivery_note
```

Methods **inside a class** run on one document: `POST /api/v2/document/Sales Order/<name>/method/submit`.

### Generic CRUD (every DocType, no code needed)

| Action | v1 | v2 |
| --- | --- | --- |
| List | `GET /api/resource/Sales Order?fields=[…]&filters=[…]` | `GET /api/v2/document/Sales Order` |
| Read | `GET /api/resource/Sales Order/<name>` | `GET /api/v2/document/Sales Order/<name>` |
| Create | `POST /api/resource/Customer` | `POST /api/v2/document/Customer` |
| Update | `PUT /api/resource/Customer/<name>` | `PATCH /api/v2/document/Customer/<name>` |
| Delete | `DELETE /api/resource/Customer/<name>` | `DELETE /api/v2/document/Customer/<name>` |
| Field list | – | `GET /api/v2/doctype/Sales Order/meta` |
| Count | – | `GET /api/v2/doctype/Sales Order/count` |

Example, listing open orders:

```
GET /api/resource/Sales Order?fields=["name","customer","grand_total","status"]
    &filters=[["status","=","To Deliver and Bill"]]&limit_page_length=20
```

### The built-in API catalogue (v16)

Log in as a System User, then open these:
- `/api/v2/discovery`: every API on the site. Ours has **1,698** methods plus **339** document methods.
- `/api/v2/discovery/search?q=delivery`: search the catalogue.
- `/api/v2/discovery/method/<dotted.path>`: one method with its parameters.

Whitelisted functions per app: frappe 722, erpnext 846. Within ERPNext: buying 31, selling 64, stock 168, setup 36.

### Key APIs for our MVP

**Login**

| API | Code |
| --- | --- |
| `POST /api/method/login` (runs during request setup) | `apps/frappe/frappe/auth.py:135` |
| `logout` | `apps/frappe/frappe/handler.py:117` |
| `frappe.auth.get_logged_user` | `auth.py:460` |
| `sign_up`, `reset_password`, `update_password` | `apps/frappe/frappe/core/doctype/user/user.py:1322`, `:1417`, `:1130` |
| `test_password_strength`, `generate_keys` | `user.py:1186`, `:1701` |

**Onboarding**

| API | Code |
| --- | --- |
| `setup_complete` | `apps/frappe/frappe/desk/page/setup_wizard/setup_wizard.py:78` |
| `load_languages`, `load_messages`, `load_user_details` | `setup_wizard.py:577`, `:564`, `:611` |

**Buying** (in `apps/erpnext/erpnext/`)

| API | Code |
| --- | --- |
| Purchase Order → Receipt: `make_purchase_receipt` | `buying/doctype/purchase_order/purchase_order.py:889` |
| Purchase Order → Invoice: `make_purchase_invoice` | `purchase_order.py:954` |
| Change status / close: `update_status`, `close_or_unclose_purchase_orders` | `purchase_order.py:1089`, `:852` |
| Purchase Receipt → Invoice / Return | `stock/doctype/purchase_receipt/purchase_receipt.py:1615`, `:1779` |

**Selling** (in `apps/erpnext/erpnext/`)

| API | Code |
| --- | --- |
| Sales Order → Delivery Note: `make_delivery_note` | `selling/doctype/sales_order/sales_order.py:1439` |
| Sales Order → Invoice: `make_sales_invoice` | `sales_order.py:1623` |
| Change status / close | `sales_order.py:2222`, `:1235` |
| Delivery Note → Invoice / Return | `stock/doctype/delivery_note/delivery_note.py:1019`, `:1370` |
| Customer → Quotation / Payment | `selling/doctype/customer/customer.py:577`, `:627` |

**Shared**

| API | Code |
| --- | --- |
| Fill rate, unit and warehouse when an item is picked: `get_item_details` | `apps/erpnext/erpnext/stock/get_item_details.py:88` |
| Search box for link fields: `search_link` | `apps/frappe/frappe/desk/search.py:41` |
| Submit / Cancel / Discard any document | `apps/frappe/frappe/model/document.py:1665`, `:1670`, `:1675` |

**Changing an API without editing ERPNext:** our app's `hooks.py` can use `override_whitelisted_methods`. Frappe checks for an override before running any method (`apps/frappe/frappe/handler.py:70`).

---

## 11. Buying and selling flows

### The Comfort Chairs story as documents

**Selling: the customer orders 10 chairs**

```
Quotation ──► Sales Order ──► Delivery Note ──► Sales Invoice ──► Payment Entry
 (offer)       (confirmed)     (chairs leave)     (bill sent)       (money in)
```

**Buying: wood is needed to make the chairs**

```
Material Request ──► Purchase Order ──► Purchase Receipt ──► Purchase Invoice ──► Payment Entry
 (we need wood)       (order sent)       (wood arrives)       (supplier bill)       (money out)
```

### What "Submit" does behind the scenes

| Document submitted | Stock | Accounts |
| --- | --- | --- |
| Purchase Receipt | wood **goes up** (`purchase_receipt.py:413`) | stock value booked, waiting for the supplier's bill (`purchase_receipt.py:414`) |
| Purchase Invoice | – | we owe the supplier |
| Delivery Note | chairs **go down** (stock ledger, `delivery_note.py:533`) | cost of goods sold (`delivery_note.py:535`) |
| Sales Invoice | – | the customer owes us; sales income |
| Payment Entry | – | the money moves |

The user only sees "Delivered" or "Paid". Underneath, ERPNext keeps the **stock ledger** and the **general ledger** correct.

### The "Create" buttons are mapper functions

On a submitted Sales Order, **Create → Delivery Note** works like this:
1. The button in `sales_order.js:1086-1088` calls the server function `make_delivery_note` (`sales_order.py:1439`).
2. That function uses `get_mapped_doc` (`sales_order.py:1551` → `apps/frappe/frappe/model/mapper.py:55`). It copies the customer, the items and the pending quantities into a **new, unsaved** Delivery Note, linked back to the order.
3. The user checks it, saves it and submits it.

Every arrow in the flows above works this way, through a `make_*` function.

### The controller family tree (shared rules)

```
SalesOrder     → SellingController (controllers/selling_controller.py:25)
                   → StockController (controllers/stock_controller.py:127)
                     → AccountsController (controllers/accounts_controller.py:134)
                       → TransactionBase → Document

PurchaseOrder  → BuyingController (controllers/buying_controller.py:47)
                   → SubcontractingController (controllers/subcontracting_controller.py:40)
                     → StockController → AccountsController → …
```

Rules written once in `AccountsController` (taxes, totals, currency…) work for every buying and selling document.

**Starting files:** `apps/erpnext/erpnext/selling/doctype/sales_order/` (`SalesOrder` `:80`, `validate` `:286`, `on_submit` `:576`) and `apps/erpnext/erpnext/buying/doctype/purchase_order/` (`PurchaseOrder` `:39`, `validate` `:211`, `on_submit` `:562`).

*A detailed code walk of both flows is the next learning step.*

---

## 12. Modules: can we keep only Buying and Selling?

### No, ERPNext installs as one app

All **21 modules (535 DocTypes)** are installed together (`apps/erpnext/erpnext/modules.txt`), and there is no per-module install. The modules depend on each other:

- **Code:** `selling/` imports from `accounts` 99 times and from `stock` 98 times. `buying/` imports from `accounts` 58 times and from `stock` 43 times.
- **Classes:** Selling and Buying controllers are built on StockController and AccountsController (section 11).
- **Data:** a Sales Order links to 10 Accounts DocTypes (Cost Center, taxes, Payment Schedule…), 6 Setup DocTypes (Company, Customer Group…), 3 Stock DocTypes (Warehouse, Price List…), plus Projects and Buying.

In practice we use **Selling + Buying + Stock + Accounts + Setup**. The rest (CRM, Support, Quality, Projects, Assets, Manufacturing…) stays installed but unused.

### How to show only what we need

| Layer | What we do | Effect |
| --- | --- | --- |
| **Next.js** (main) | Build only the login, onboarding, buying and selling screens | Users only see what we build |
| **Roles** (security) | Give users only roles like Sales User, Purchase User, Stock User, Accounts User | **Real protection:** APIs refuse what the roles don't allow |
| **Desk hiding** (optional) | Module Profile / "Block Modules" on the User, hidden Workspaces | Hides modules in the `/desk` sidebar only. **Not security** (`apps/frappe/frappe/utils/user.py:170-174`) |

### Do unused modules cost money? Hardly

Measured on our bench:

| Resource | Unused modules | Context |
| --- | --- | --- |
| Disk (code) | ~20 MB | the whole ERPNext app is 222 MB |
| Database | ~7 MB of empty tables | the whole database is 52 MB, 799 tables |
| RAM | **0 MB** for CRM, Support, Quality, Telephony, Maintenance | Python only loads code when it is used |
| CPU | ~22 light background jobs (daily/hourly) | they find empty tables and finish fast |

In a test, loading the 6 buy/sell DocTypes raised memory from 63 MB to 109 MB. CRM, Support and Quality code was **never loaded**.

**Cost depends on users, traffic and data**, not on module count. Our full dev stack uses about 1 GB of RAM: MariaDB 326 MB, the web server ~390 MB, and the rest is small.

**Optional:** stop unused jobs under **Scheduled Job Type → "Stopped"**. **Never delete** modules or tables; `migrate` and updates would break.

---

## 13. Our product: a Next.js frontend on ERPNext

**Goal:** our own product.
- **MVP:** login, onboarding, buying and selling.
- **Frontend:** Next.js.
- **Backend:** ERPNext, plus our own app for custom logic.
- **Packaging:** containers, set up the same way for dev and deploy.

### Yes, a separate frontend works

ERPNext is then used **headless**: it is the backend and Next.js is the whole UI. Every ERPNext site already exposes the full REST API.

### One domain, with a proxy in front

```
https://app.ourproduct.com
   ├── /            → Next.js
   └── /api, /assets, /files, /socket.io → Frappe
```

**Why one domain:** login sets the HttpOnly `sid` cookie, and the browser only sends it back to the **same domain**. The proxy also tells Frappe which site to use, through the `X-Frappe-Site-Name` header (`apps/frappe/frappe/app.py:191`).

### Login options for Next.js

| Option | How | When |
| --- | --- | --- |
| **Session cookie** (recommended for users) | Next.js posts `usr` and `pwd` to `/api/method/login` on the same domain | Normal user login |
| **API key + secret** | The **Next.js server** sends `Authorization: token key:secret` | Server-to-server, service accounts |
| **OAuth** | Frappe is the OAuth provider | Many apps sharing one login |

- ⚠️ **Never put an API secret in browser code.** Anyone could read it.
- If the browser calls Frappe on **another domain**, that site must allow it with `allow_cors` in its site config (`apps/frappe/frappe/app.py:295-316`). The same-domain proxy avoids this.
- Send only `usr` and `pwd` to `/api/method/login`, without the `cmd` field the desk sends. The server logs `cmd` as deprecated (`app.py:128`).

### What needs our own app (`our_app`)

A frontend can only use what the API already offers. These need backend code in `our_app`:
- new business rules (for example "orders above ₹1 lakh need approval")
- APIs made for one screen
- new DocTypes in code
- overrides through hooks: `doc_events`, `override_whitelisted_methods`, `override_doctype_class`, fixtures

### Three ways to run it

| Option | We build | Custom backend logic | Good for |
| --- | --- | --- | --- |
| **A.** Frontend only, on an existing ERPNext (a client's site or a Frappe Cloud shared site) | Next.js | ❌ database-only customizations | demos, quick MVP |
| **B.** Frappe Cloud private bench + `our_app` | Next.js + `our_app` | ✅ | the product, without running servers |
| **C.** Self-hosted Docker (our plan) | Next.js + `our_app` + deploy setup | ✅ | full control, lowest cost at scale |

Next.js code written against A works unchanged on B and C, because the API is the same.

---

## 14. Docker: folder structure for dev and production

**The bench layout stays the same inside Docker** (`apps/`, `sites/`, `env/`, `logs/`). What changes:
- MariaDB and Redis run as **separate containers**.
- In production, the code is **baked into an image**.

We'll use the official **frappe_docker** project (github.com/frappe/frappe_docker, branch `version-16`).

### Three repos

| Repo | What's in it |
| --- | --- |
| `our_app` | Our Frappe app: backend code (hooks, APIs, DocTypes, fixtures) |
| `our-web` | Next.js frontend |
| `our-deploy` | Our copy of frappe_docker: dev container, compose files, `apps.json`, CI |

### On a developer's laptop

```
~/our-product/                          ← keep it in the WSL filesystem, not on D: (much faster)
├── our-deploy/                         ← REPO: dev + deploy setup
│   ├── apps.json                       ← ★ ONE app list (erpnext + our_app) for dev AND prod
│   ├── .devcontainer/                  ← from frappe_docker's devcontainer-example/
│   │   ├── devcontainer.json           ← VS Code "Reopen in Container"
│   │   └── docker-compose.yml          ← mariadb, redis-cache, redis-queue, frappe (+ web, proxy)
│   ├── development/
│   │   ├── installer.py                ← creates the bench: python installer.py -j ../apps.json
│   │   └── frappe-bench/               ← ★ SAME layout as today (git-ignored)
│   │       ├── apps/frappe, apps/erpnext
│   │       ├── apps/our_app/           ← ★ REPO: OUR backend code
│   │       └── sites/  env/  logs/  Procfile
│   ├── proxy/nginx.conf                ← / → Next.js, /api… → Frappe (dev and prod)
│   ├── compose.yaml + overrides/       ← production stack
│   ├── images/layered/Containerfile    ← builds our ERP image from apps.json
│   ├── example.env → .env              ← image tags, passwords, domain (git-ignored)
│   └── .github/workflows/build.yml     ← CI builds both images
└── our-web/                            ← REPO: Next.js
    ├── app/login, app/onboarding, app/buying, app/selling
    ├── lib/frappe.ts                   ← the one place that calls Frappe APIs
    └── Dockerfile
```

Inside `our_app`:

```
our_app/
├── our_app/
│   ├── hooks.py              ← doc_events, overrides, fixtures
│   ├── api/                  ← our own @frappe.whitelist APIs for Next.js
│   ├── <our_module>/doctype/ ← our DocTypes
│   ├── fixtures/             ← exported customizations
│   └── patches.txt
└── pyproject.toml
```

### On the production server: no source code

```
/opt/our-product/
├── compose.yaml + overrides/  proxy/nginx.conf
└── .env                       ← ERP_IMAGE=…/our-erp:1.4.0, WEB_IMAGE=…/our-web:1.4.0, secrets, domain

Volumes (the only data):  sites → …/frappe-bench/sites   logs   db-data

Image our-erp:1.4.0 → /home/frappe/frappe-bench/   (same layout again)
                       ├── apps/frappe, erpnext, our_app   ← baked in from apps.json
                       ├── env/  assets/
                       └── sites/ (volume)  logs/ (volume)
```

**Containers on the server:**
- `proxy` → `web` (Next.js), or → `frontend` (Frappe's nginx) → `backend` (gunicorn) and `websocket`
- background: `queue-short`, `queue-long`, `scheduler`
- data: `db`, `redis-cache`, `redis-queue`
- `configurator` runs once at startup

### Today vs Docker

| | Today (WSL) | Docker dev | Production |
| --- | --- | --- | --- |
| Bench folder | `~/frappe-bench` | `our-deploy/development/frappe-bench` | inside the image |
| MariaDB / Redis | Ubuntu service / bench | containers | containers |
| How it runs | `bench start` | `bench start` inside the container | one container per process |
| Our backend | – | `apps/our_app` (live editing) | baked into the image |

### Releasing a version

1. Tag `our_app` and `our-web`.
2. CI builds the images and pushes them to the registry.
3. On the server, change the tags in `.env`, then run `docker compose pull && docker compose up -d`.
4. Run `bench --site <site> migrate` in the backend container.

**Same for dev and prod:** one `apps.json`, the same versions, the same database and Redis images, the same proxy rules. Only the way processes run differs.

**Before starting:** Docker Desktop's WSL integration must be turned on. It is currently off on our laptop.

---

## 15. Frappe Cloud

Frappe Cloud is Frappe's **hosting**. It is not a separate API product. Each site you create there has the same API as ours.

Two different APIs, not to be confused:
- **The site API** (`https://<site>/api/...`): business data. This is what Next.js uses.
- **The Frappe Cloud dashboard API**: managing sites and backups. It uses the `X-Press-Team` header.

Facts from Frappe Cloud's docs (December 2026):
- **Developer mode cannot be enabled.** Custom DocTypes must ship inside a custom app.
- **Shared ("public") benches can't add custom apps.** Our own app needs a **private bench**:
  - a payment method on the account (not available on trial)
  - sites on **USD 25 and above** plans
- **Prices:** shared Sites from **$10/month**, Servers from **$40/month**.
- Plans are limited by **CPU time**, and an API-heavy frontend uses it up. Check the limits in their dashboard before choosing.

Sources: [Site Config](https://docs.frappe.io/cloud/sites/site-config) · [Benches](https://docs.frappe.io/cloud/benches) · [Pricing](https://frappe.io/cloud/pricing) · [Frappe Cloud API auth](https://docs.frappe.io/cloud/api/authentication) · [Frappe REST API auth](https://docs.frappe.io/framework-git/rest-api/authentication)

---

## 16. Team rules

1. **Never edit `apps/frappe` or `apps/erpnext`.** `bench update` overwrites them, and we can't push to them.
2. **All our work goes in `our_app`:** hooks, APIs, DocTypes, fixtures and patches.
3. **When creating a DocType in the browser, pick a module of `our_app`.** Otherwise the files land in ERPNext's repo.
4. **Make changes in dev, commit them, deploy them.** Production gets changes only through deploy + `bench migrate`.
5. **Ship Customize Form changes as code:** Export Customizations, or fixtures.
6. **Never write to ERPNext's tables directly.** Use documents and APIs, so validation, stock and accounts stay correct.
7. **Never expose API secrets to the browser.** Use the session cookie for users, and keys only on the server.
8. **Use roles for security.** Hiding modules is not security.
9. **The `frappe-bench` folder is not a git repo.** Never commit it. Deploy apps (git) plus site data (backup/restore).

---

## 17. Glossary

| Term | Meaning |
| --- | --- |
| **App** | A git repo of Frappe code (frappe, erpnext, our_app) |
| **Site** | One customer's database, settings and files |
| **Module** | A group of DocTypes inside an app (Selling, Buying…). It decides the folder |
| **DocType** | The definition of one kind of record. It becomes a table, a form and an API |
| **Document** | One saved record of a DocType |
| **Child table** | A table inside a document (the items of a Sales Order) |
| **Single** | A DocType with one record only (settings) |
| **Controller** | The `.py` class with a DocType's server rules |
| **docstatus** | 0 Draft, 1 Submitted, 2 Cancelled |
| **Hook** | A setting in `hooks.py` that plugs an app into Frappe |
| **Whitelisted method** | A Python function marked `@frappe.whitelist()`, callable at `/api/method/<path>` |
| **Meta** | A DocType's definition loaded at runtime, customizations included |
| **Custom Field / Property Setter** | Database records that add a field to, or change, an existing DocType |
| **Fixtures** | Database records exported as JSON into an app, imported by `migrate` |
| **Developer mode** | Site setting that makes DocType changes write code files |
| **`bench migrate`** | Syncs code (DocType JSON, patches, fixtures) into a site's database |
| **sid** | The session cookie that keeps you logged in |
| **CSRF token** | A header that proves a change request came from our own page |
| **API key / secret** | Credentials for programs, sent on every request |
| **Setup wizard** | First-run screens; ends with `setup_complete` |
| **Mapper (`make_*`)** | A function that creates the next document from the current one |
| **Headless** | Using ERPNext only as a backend, with our own frontend |
| **frappe_docker** | The official Docker setup for Frappe and ERPNext |

---

## 18. What's next

- [ ] **Permissions:** roles, DocPerm, User Permissions. Starting point: `apps/frappe/frappe/permissions.py` (`has_permission` `:81`)
- [ ] **Onboarding hands-on:** run the setup wizard on `comfortchairs.localhost` and watch `setup_complete`
- [ ] **Buying flow in code:** Purchase Order → Purchase Receipt → Purchase Invoice
- [ ] **Selling flow in code:** Sales Order → Delivery Note → Sales Invoice
- [ ] **Create `our_app`** (`bench new-app`) and install it on a site
- [ ] **Docker:** turn on Docker Desktop WSL integration and try the frappe_docker dev container
- [ ] **Next.js prototype:** a login page that calls `/api/method/login` through a same-domain proxy

**Related notes in this folder:**
- `2026-12-08-team-update.md`: first team update (setup and architecture)
- `2026-12-08-how-to-create-a-new-site.md`: creating and removing sites, step by step
