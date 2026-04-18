# Cloud Agent Starter Skill: Run and test this codebase

Use this as the default first-run playbook for Cloud agents working in this Webasyst repository.

## 1) Quick orientation (where things live)

- Framework entrypoints:
  - `index.php` -> web app dispatcher (or installer fallback).
  - `install.php` -> installer entrypoint.
  - `api.php` -> API entrypoint.
  - `cli.php` and `wa.php` -> CLI dispatchers.
- Runtime config (most day-1 edits happen here):
  - `wa-config/config.php` (debug, backend URL, mod_rewrite).
  - `wa-config/db.php` (database credentials).
  - `wa-config/apps.php` (enabled apps).
  - `wa-config/routing.php` (domain route map).
  - `wa-config/waid.php` (Webasyst ID endpoints; useful for auth mocking/disabling external dependency).
- Core backend/system code:
  - `wa-system/webasyst/**`
  - `wa-system/config/**`
- Product apps:
  - `wa-apps/<app_id>/**` (examples: `team`, `site`, `blog`, `photos`, `contacts`).
- Cross-app plugins:
  - `wa-plugins/**`

## 2) First 5 minutes setup (Cloud-safe defaults)

1. Confirm PHP is available:
   - `php -v`
2. Confirm repo entrypoints are present:
   - `ls index.php install.php api.php cli.php wa.php`
3. Set Cloud-friendly config defaults in `wa-config/config.php`:
   - keep `'debug' => true`
   - if clean URLs are broken in your environment, set `'mod_rewrite' => false`
   - optional: set `'backend_url' => 'admin'` if tests need deterministic backend path
4. Verify DB config exists in `wa-config/db.php`.
5. Start local server from repo root:
   - `php -S 127.0.0.1:8080 -t .`

Notes:
- If `wa-config/SystemConfig.class.php` is missing, the app routes to installer automatically.
- Installer login URL after successful install is:
  - rewrite on: `/webasyst/`
  - rewrite off: `/index.php/webasyst/`

## 3) Login + installation workflow (practical)

### A. If already installed

1. Open backend URL:
   - default: `http://127.0.0.1:8080/webasyst/`
   - fallback (rewrite off): `http://127.0.0.1:8080/index.php/webasyst/`
2. Sign in with existing admin credentials.
3. Smoke check post-login:
   - dashboard loads
   - open profile (`?module=profile`)
   - logout (`?action=logout`) and login again

### B. If not installed yet

1. Open `http://127.0.0.1:8080/install.php`.
2. Complete installer steps (system requirements -> files -> DB settings).
3. Use DB credentials from `wa-config/db.php` or update them during install.
4. Finish and open generated backend login URL.

## 4) Feature flags / environment toggles to set or mock

These are the most useful toggles for Cloud agents:

### System-level toggles (`wa-config/config.php`)

- `debug`:
  - `true` while implementing/debugging.
- `mod_rewrite`:
  - set `false` if route issues in built-in server or missing rewrite support.
- `backend_url`:
  - set explicitly (e.g., `admin`) if tests depend on fixed URLs.

### App enablement (`wa-config/apps.php`)

- Enable only target apps to reduce noise, e.g.:
  - `'team' => true`, `'site' => true`, `'blog' => true`, `'photos' => true`.
- Temporarily disable unrelated apps when narrowing a bug.

### Auth/network dependency mock (`wa-config/waid.php`)

- For tasks that should not call external Webasyst ID endpoints, either:
  - point endpoints to local mock server, or
  - use a known unreachable endpoint to verify graceful error handling paths.

## 5) Common run/test workflows by codebase area

Keep tests concrete and narrow. Prefer area-specific checks over full-suite runs.

### Area: core framework + backend shell (`wa-system/**`, `index.php`, `wa-config/**`)

Workflow:
1. Edit target files.
2. Run syntax checks:
   - `php -l index.php`
   - `php -l wa-config/config.php`
   - `php -l <each changed php file>`
3. Run server:
   - `php -S 127.0.0.1:8080 -t .`
4. Manual smoke:
   - backend login page loads
   - login succeeds
   - dashboard renders
   - logout/login round-trip succeeds

High-signal regressions to watch:
- redirect loops between `/webasyst/` and `/index.php/webasyst/`
- broken path generation when `mod_rewrite=false`

### Area: app-specific logic (`wa-apps/<app_id>/**`)

Workflow:
1. Ensure app is enabled in `wa-config/apps.php`.
2. Open app backend under backend URL, e.g.:
   - `/webasyst/team/`, `/webasyst/blog/`, `/webasyst/photos/`
3. Execute app-focused smoke path:
   - list page loads
   - create/edit action relevant to change
   - save + reload to verify persistence
4. If app has CLI hooks, run related command via `cli.php`.

Examples:
- Blog scheduled/reminder flows:
  - `php cli.php blog reminder`
  - `php cli.php blog schedule`
- Generic framework CLI checks:
  - pre-install safe: `php cli.php`
  - installed-only (requires `wa-config/SystemConfig.class.php`): `php wa.php help`

### Area: plugin integrations (`wa-plugins/**`, app plugins)

Workflow:
1. Enable/attach plugin in target app settings.
2. If plugin depends on external API (shipping/sms/payment), use mock credentials or stub endpoints.
3. Trigger the exact plugin action path (quote request, send test message, payment callback simulation, etc.).
4. Verify:
   - no fatal errors
   - expected UI status or stored result
   - meaningful error reporting when endpoint is intentionally unreachable

### Area: installer/bootstrap (`wa-installer/**`, `install.php`)

Workflow:
1. Start from clean or semi-clean state (as task requires).
2. Open `/install.php` and execute full installer path.
3. Validate generated config artifacts:
   - `wa-config/SystemConfig.class.php`
   - `wa-config/db.php`
   - `wa-config/config.php`
4. Confirm final backend login URL works with both rewrite modes when relevant.

## 6) Standard command checklist for PR-ready confidence

Run the subset relevant to your change:

- Syntax/lint:
  - `php -l <changed_file.php>` for each changed PHP file.
- App routing sanity:
  - open changed backend/frontend route(s) manually.
- Auth sanity:
  - login, navigate, logout, login.
- CLI sanity (if touched):
  - pre-install safe: `php cli.php`
  - installed-only: `php wa.php help` and/or specific `php cli.php <app> <action>` command.

## 7) Troubleshooting cheatsheet

- Backend 404 at `/webasyst/`:
  - set `'mod_rewrite' => false`, retry with `/index.php/webasyst/`.
- Installer shown unexpectedly:
  - check that `wa-config/SystemConfig.class.php` exists.
- Auth weirdness after config edits:
  - hard refresh and re-login; verify `backend_url` value in `wa-config/config.php`.
- DB errors:
  - verify host/user/password/database in `wa-config/db.php`.

## 8) How to keep this skill updated

Whenever a new testing trick or runbook lesson is discovered:

1. Add it immediately under the relevant area section above (core/app/plugin/installer).
2. Record exact command(s), URL(s), and preconditions (rewrite mode, app enabled, mock endpoint, etc.).
3. Prefer concrete “do X -> expect Y” steps over generic advice.
4. If a step replaces an older one, update in place instead of appending duplicates.
5. Keep this skill minimal: only retain workflows that repeatedly unblock Cloud agents.
