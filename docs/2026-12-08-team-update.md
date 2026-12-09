# ERPNext exploration: team update (8 Dec 2026)

## Status

Two of the four To-Do items are done: the local setup and the architecture walkthrough. Auth and the buying/selling modules come next.

| To-Do item | Status | What it covered |
| --- | --- | --- |
| Set up ERPNext locally and configure the dev environment | Done | WSL2 + bench install, site, email, database access |
| Explore the overall architecture and codebase structure | Done | What `bench start` runs, the layers, DocTypes, one request traced through the code |
| Understand authentication: login and user onboarding | Next | Login, sessions, API keys, setup wizard |
| Explore the buying and selling modules | Next | Purchase Order and Sales Order flows in the code |

## Local setup

ERPNext v16 runs on a Windows 11 laptop inside WSL2 (Ubuntu 24.04), installed with bench. No Docker is involved.

| Part | Version or detail |
| --- | --- |
| Frappe framework | v16.63.2, branch version-16 |
| ERPNext | v16.62.0, branch version-16 |
| bench CLI | 5.31.1, installed with uv |
| Python | 3.14 (uv) |
| Node.js | 24 (nvm) |
| MariaDB | 11.8, always-on Ubuntu service, port 3306 |
| Redis | 7, started by bench on ports 13000 and 11000 |
| Site | erpnext.localhost at http://localhost:8000, developer mode on, setup wizard done |
| Email | A Gmail test account as the default outgoing account |

The workspace folder (frappe-bench) is not a git repo. Only the apps inside it are, and client work goes in our own custom app, never in `apps/frappe` or `apps/erpnext`.

## What bench start runs

`bench start` uses no Docker. It hands over to honcho, a process manager, which starts the 7 processes listed in the bench's Procfile and merges their logs into one terminal.

| Process | What it does | Port |
| --- | --- | --- |
| redis_cache | Cache and login sessions | 13000 |
| redis_queue | Queue of background jobs; also carries live-update messages | 11000 |
| web | Python web server (Werkzeug, development only): every page and API call | 8000 |
| socketio | Node.js server that pushes live updates to the browser | 9000 |
| watch | Rebuilds JS and CSS when a file changes, then reloads the browser | none |
| schedule | Timer that queues the scheduled jobs listed in each app's hooks.py | none |
| worker | Takes jobs off the queue and runs them | none |

MariaDB is not started by bench. It is an always-on Ubuntu service on port 3306.

Example of the pieces working together: clicking Email on a document saves the mail in the Email Queue table. The scheduler then queues `frappe.email.queue.flush`, and the worker sends it. If schedule or worker is not running, mails stay "Not Sent".

On a production server, nginx, gunicorn and supervisor replace honcho and the development web server.

## Architecture

```
ERPNext is an app on Frappe, and each site keeps its own database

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
| | Selling, Buying, Stock,        |  | Client changes: hooks, custom  | |
| | Accounts and more              |  | DocTypes, fixtures. Never      | |
| | 535 DocTypes                   |  | edit erpnext or frappe.        | |
| +--------------------------------+  +--------------------------------+ |
|                                                                        |
+------------------------------------------------------------------------+
                 |  SQL queries                        |  cache, sessions, jobs
                 v                                     v
+----------------------------------+  +----------------------------------+
| MariaDB (port 3306)              |  | Redis (ports 13000, 11000)       |
| One database per site            |  | Cache and login sessions         |
| A table per DocType              |  | Queue for jobs, live updates     |
+----------------------------------+  +----------------------------------+
```

Apps hold the code and sites hold the data. One bench can host many client sites, each with its own database and installed apps. Frappe picks the site from the request's hostname (`frappe/app.py:191`). Our client work goes in our own custom app, so `bench update` never overwrites it.

## DocType: the building block of everything

A DocType defines one kind of record, such as Customer or Sales Order; each saved record is called a document. Think of a DocType as a spreadsheet's column layout, and each document as one row.

Every DocType folder holds three main files:

| File | Job | Sales Order example |
| --- | --- | --- |
| `.json` | The definition: fields, child tables, naming, role permissions | Fields such as customer, delivery_date and the items table |
| `.py` | Server-side business rules in a controller class, run on events such as validate, on_submit, on_cancel | `validate_delivery_date` stops a save if the delivery date is before the order date (`sales_order.py:447`) |
| `.js` | Browser-side form behaviour: what happens when a field changes, extra buttons | Adds the Create > Delivery Note button (`sales_order.js:1086`) |

From the `.json` alone, Frappe gives us without extra code:

- A database table named `tab` + the DocType name, such as `tabSales Order`
- A form and a list view in the desk, for example /desk/sales-order
- A REST API for create, read, update and delete at `/api/resource/<DocType>`
- Role-based permissions, search and filters

The `.py` and `.js` only add behaviour on top. The table is created or altered when the DocType is saved or synced by `bench migrate` (`doctype.py:567`). In developer mode, a DocType created in the browser also writes these files into the app folder (`doctype.py:582-587`). At runtime Frappe reads the definition from the database, not from the `.json`, so Customize Form changes apply without editing files.

## How one request travels through the code

Reading one document over the REST API passes through 9 steps, all in the Frappe framework. ERPNext only supplies the DocType's class and rules. Request traced: `GET /api/resource/Sales Order/<name>`.

1. The web server receives the request and calls `application()` (`frappe/app.py:111`).
2. The site is picked from the hostname, and that site's database is connected (`app.py:190`).
3. The user is identified from the `sid` login cookie, or from an API key or token header (`auth.py:142`, `auth.py:641`).
4. Paths starting with `/api/` go to the REST handler `read_doc` (`api/v1.py:73`).
5. The Python class is found from the DocType name: "Sales Order" becomes class `SalesOrder` in sales_order.py (`model/document.py:127`).
6. The field list is loaded from the database, plus Custom Fields and Customize Form changes, and cached (`model/meta.py:68`).
7. The row is read with plain SQL, `SELECT * FROM tabSales Order WHERE name = %s`, then its child rows (`model/document.py:515`).
8. Read permission is checked, then the document is returned as JSON (`model/document.py:636`).
9. The transaction is committed for POST, PUT and DELETE, and rolled back for GET (`app.py:441`).

Tested on our site: logged in, the call returns the full document; not logged in, it returns HTTP 403. Opening a form in the desk calls `frappe.desk.form.load.getdoc`, which follows the same path. For client work, step 5 is a customization point: a custom app can swap in its own class with `override_doctype_class` in hooks.py.

## Viewing the database

The ERPNext database can be browsed from VS Code with the DBCode extension, and no other extension is needed. Connect as MariaDB to host 127.0.0.1, port 3306, with the site's database user from `sites/<site>/site_config.json` or the MariaDB root user.

What the tables look like:

- One database per site, with a generated name such as `_21773f1acdeb50f4`; ours has 798 tables.
- Each DocType is a table named `tab` + its name, such as `tabSales Order` and `tabSales Order Item`.
- Every table has the same standard columns: name, owner, creation, modified, modified_by, idx and docstatus (0 Draft, 1 Submitted, 2 Cancelled).
- Child rows point to their parent through the parent, parenttype and parentfield columns.
- Settings DocTypes such as Selling Settings have no table of their own; their values are rows in `tabSingles`.

Rule: read only. Writing to ERPNext tables directly skips validation, skips the accounting and stock entries, and leaves stale values in the Redis cache.

Issue found and fixed: a Windows MySQL 8 service (MySQL80) also listened on port 3306. Windows tools reached it instead of MariaDB in WSL, giving "Access denied for user root". The fix was to stop MySQL80, set it to Manual start and restart MariaDB in WSL. Anyone with MySQL on Windows will hit this; the alternative is opening the project with VS Code's WSL extension.

## Next steps and open questions

The next session starts with authentication, then onboarding, then the buying and selling flows in the code.

- [ ] Authentication: login, the sid cookie, sessions, API keys and tokens, two-factor login, role permissions
- [ ] Onboarding: the setup wizard and module onboarding
- [ ] Buying flow: from Purchase Order to Purchase Invoice, in the code
- [ ] Selling flow: from Sales Order to Delivery Note and Sales Invoice, in the code
- [ ] Next.js frontend: a separate Next.js UI on the Frappe backend looks possible through the REST API. Still to confirm: how an external frontend logs in, CORS settings, and which desk features we would rebuild.
- [ ] Setup scripts and team README (D:\frappe-setup): put the folder in git and replace the README's org URL placeholder
