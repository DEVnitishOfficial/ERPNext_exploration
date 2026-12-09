# How to create a new site (multi-tenancy) and go back

Tested on 8 Dec 2026 with Frappe v16.63.2, ERPNext v16.62.0 and bench 5.31.1. This bench runs on WSL2 Ubuntu 24.04.

## The idea in one minute

- **One bench serves many sites.** All sites share the same code (the apps), but each site has its **own database, its own users, its own files and its own settings**.
- **The hostname picks the site.** Frappe takes the name from the URL (`comfortchairs.localhost`) and looks for a folder with exactly that name in `sites/`.
- **The catch:** if `default_site` is set, the dev server is locked to that one site and ignores the hostname. To use several sites side by side, remove `default_site` (Step 3).

Example used below: a new site called `comfortchairs.localhost`, next to the existing `erpnext.localhost`.

## Where to run the commands

Run everything in the **Ubuntu (WSL) terminal**, inside the bench folder:

```bash
cd ~/frappe-bench
```

`bench start` can keep running in another terminal while you create the site.

## Before you start

| Check | Command or place |
| --- | --- |
| MariaDB is running | `systemctl is-active mariadb` (should print `active`) |
| You know the MariaDB root password | `D:\frappe-setup\DAILY-START.md`, under "Local-only passwords" |
| The site name isn't taken yet | `bench list-sites` |

Use a name that ends in `.localhost`. Browsers treat these names as your own computer, so no DNS setup is needed.

## Step 1: Create the site

```bash
bench new-site comfortchairs.localhost \
  --install-app erpnext \
  --admin-password admin \
  --db-root-password '<MariaDB root password>'
```

| Part | Meaning |
| --- | --- |
| `comfortchairs.localhost` | The site name. It is also the hostname you will type in the browser. |
| `--install-app erpnext` | Installs ERPNext on the new site (frappe is always installed) |
| `--admin-password admin` | Password for the site's `Administrator` user. `admin` is fine for local practice only. |
| `--db-root-password` | MariaDB root password, needed to create the new database. If you leave it out, bench asks for it. |

It takes about 1–2 minutes. Behind the scenes it:

1. creates the folder `sites/comfortchairs.localhost/` with its own `site_config.json`
2. creates a **new MariaDB database and database user**, both with a generated name such as `_9eaca6068db4adf9`
3. installs the frappe and erpnext tables into that database
4. sets the Administrator password

At the end it prints `*** Scheduler is disabled ***`. That's normal; Step 2 fixes it.

## Step 2: Turn on background jobs for the new site

New sites start with the scheduler **off**, which means no emails and no scheduled jobs.

```bash
bench --site comfortchairs.localhost enable-scheduler
bench --site comfortchairs.localhost scheduler status
```

The second command should print `Scheduler is enabled for site comfortchairs.localhost`.

## Step 3: Let the server pick the site by hostname (once per bench)

```bash
bench config remove-common-config default_site
```

Then **restart bench**: press **Ctrl+C** in the `bench start` terminal and run `bench start` again. The web server reads this setting only when it starts.

You only need this once. The next time you create a site, skip it.

After this:

- `http://localhost:8000` **no longer opens a site**, because no site is called "localhost". Use the full site names.
- Every bench command needs `--site <name>`, for example `bench --site erpnext.localhost migrate`.

## Step 4: Open the sites in the browser

Use Chrome, Edge or Firefox:

| URL | What you see |
| --- | --- |
| http://erpnext.localhost:8000 | The existing site, same login as before |
| http://comfortchairs.localhost:8000 | The new site. Log in as `Administrator` / `admin`, then the setup wizard starts. |

## Step 5: Check that the sites are really separate

| Check | How |
| --- | --- |
| Separate databases | `grep db_name sites/*/site_config.json` shows two different names. In DBCode (root login), refresh to see both databases. |
| Separate users | Create a user on one site, then try logging in with it on the other. It fails. |
| Separate logins | Stay logged in on both sites in two tabs. Each site gets its own `sid` cookie. |
| Apps per site | `bench --site comfortchairs.localhost list-apps` |
| All sites in the bench | `bench list-sites` |

One scheduler and one worker serve **every** site automatically, so there's nothing extra to start.

## Going back to the previous setting (one site at localhost:8000)

```bash
bench use erpnext.localhost
```

Then restart bench (Ctrl+C, then `bench start`).

Result:

- `http://localhost:8000` opens `erpnext.localhost` again.
- Bench commands without `--site` use `erpnext.localhost` again.
- The other site **still exists** (folder and database), but the dev server won't show it while `default_site` is set. To reach it again, repeat Step 3.

## Removing a site completely (optional)

```bash
bench drop-site comfortchairs.localhost --db-root-password '<MariaDB root password>'
```

This command:

1. takes a **backup** first (add `--no-backup` to skip it)
2. **deletes** the site's database and database user
3. moves the site folder to `~/frappe-bench/archived/sites/comfortchairs.localhost`

Check the result with `bench list-sites`.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| `comfortchairs.localhost:8000` shows the **other** site | `default_site` is still set, or bench wasn't restarted. Do Step 3, then restart. |
| `404 Not Found` with "... does not exist" | No site folder with that exact name. Check the spelling with `bench list-sites`. |
| `http://localhost:8000` gives 404 | Expected after Step 3. Use the full site name, or go back with `bench use erpnext.localhost`. |
| "Access denied for user root" during `new-site` | Wrong MariaDB root password. Copy it again from `DAILY-START.md`, without the backticks. |
| Browser can't reach `something.localhost` | Use Chrome or Edge. If it still fails, add `127.0.0.1 something.localhost` to `C:\Windows\System32\drivers\etc\hosts` (edit as Administrator). |
| PowerShell or a Windows tool can't find `something.localhost` | Expected: Windows itself doesn't resolve `*.localhost`, only browsers do. Test from Ubuntu: `curl -H "Host: something.localhost" http://127.0.0.1:8000/api/method/ping` |
| The new site doesn't send emails | Its scheduler is off. Do Step 2. |

## Quick reference

| Task | Command |
| --- | --- |
| List sites | `bench list-sites` |
| Create a site with ERPNext | `bench new-site <name>.localhost --install-app erpnext --admin-password <pw> --db-root-password '<root pw>'` |
| Turn on background jobs | `bench --site <name> enable-scheduler` |
| Route by hostname (multi-site) | `bench config remove-common-config default_site`, then restart bench |
| Back to one default site | `bench use erpnext.localhost`, then restart bench |
| Apps on a site | `bench --site <name> list-apps` |
| Delete a site (backup first) | `bench drop-site <name> --db-root-password '<root pw>'` |

## Where this lives in the code

| What | File |
| --- | --- |
| Site picked from the hostname | `apps/frappe/frappe/app.py:191` |
| `default_site` locks the dev server to one site | `apps/frappe/frappe/utils/bench_helper.py:119` |
| `bench use` sets `default_site` | `apps/frappe/frappe/commands/site.py:837` |
| `drop-site` backs up, deletes the database, archives the folder | `apps/frappe/frappe/commands/site.py:1024` |
