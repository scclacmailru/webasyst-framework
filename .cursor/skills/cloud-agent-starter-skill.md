# Cloud Agent Starter Skill: Run + Test Webasyst

Use this skill first when a task needs local setup, app startup, login, feature/config toggles, or reproducible tests in this repository.

## 1) Core bootstrap (framework root)

### Quick environment check

Run from repository root:

- `php -v`
- `php -m | rg "mysqli|mbstring|json|iconv|gd|imagick|spl"`

If MySQL is unavailable in cloud runtime, do not block on full install. Keep going with file-level checks and CLI flows that do not require DB writes.

### Minimal first-time setup

1. Create runtime configs from examples:
   - `cp wa-config/config.php.example wa-config/config.php`
   - `cp wa-config/db.php.example wa-config/db.php`
   - `cp wa-config/apps.php.example wa-config/apps.php`
   - `cp wa-config/locale.php.example wa-config/locale.php`
   - `cp wa-config/SystemConfig.class.php.example wa-config/SystemConfig.class.php`
2. Edit `wa-config/db.php` with active DB credentials.
3. Confirm `wa-config/config.php` has:
   - `'debug' => true` for verbose errors
   - `'mod_rewrite' => true` unless routing/debug task requires index.php style URLs

### Start app

Use PHP built-in server for cloud testing:

- `php -S 127.0.0.1:8080 -t /workspace`

Open:

- Installer: `http://127.0.0.1:8080/install.php` (first install only)
- Front controller: `http://127.0.0.1:8080/index.php`

### Login / backend access

After installation, sign in using the admin credentials created in installer.

- Default backend path is `/webasyst/` when `backend_url` is not overridden.
- If `mod_rewrite` is off, use `index.php/webasyst/`.

## 2) Feature flags and config toggles

This codebase commonly uses config + DB-backed settings instead of a single flag framework.

### Framework-level toggles (`wa-config/config.php`)

- `debug`: enable for investigation, disable before performance-sensitive checks.
- `mod_rewrite`: switch URL mode during routing/debug issues.
- `backend_url`: optional custom backend mount point.

### App-level toggles (`wa-config/apps.php`)

Enable/disable apps quickly by setting app ids to `true`/`false`.

### DB-backed app settings (practical "mock flag" workflow)

Many flows read settings through `waAppSettingsModel`.
Use a one-off PHP CLI script to seed setting values in `wa_app_settings`:

- `php -r 'require "wa-config/SystemConfig.class.php"; waSystem::getInstance(null,new SystemConfig("cli")); $m=new waAppSettingsModel(); $m->set("blog","my_flag","1"); echo "ok\n";'`

Clear/reapply by replacing `set(...)` with `del(...)` when needed.

## 3) Codebase area workflows

### A) Web entry + installer (`/`, `index.php`, `install.php`, `wa-installer/`)

Use when touching bootstrap, install, auth redirect, routing, or backend mount behavior.

Test workflow:

1. Start server: `php -S 127.0.0.1:8080 -t /workspace`
2. Smoke check:
   - `curl -I http://127.0.0.1:8080/index.php`
   - `curl -I http://127.0.0.1:8080/install.php`
3. Manual browser checks:
   - installer loads (fresh env) or backend login appears (installed env)
   - backend URL works in both rewrite and non-rewrite modes if task touched routing

### B) Framework/core + shared system libs (`wa-system/`)

Use when touching controllers, request/response, auth, model base classes, helpers, or caches.

Test workflow:

1. Run targeted command/path that executes changed code (never rely on startup-only checks).
2. Hit at least one backend and one frontend route relevant to change.
3. For model/cache changes, repeat the same request twice to validate cached path behavior.
4. If CLI-related, run via:
   - `php wa.php help`
   - or `php cli.php <app_id> <action>`

### C) App modules (`wa-apps/<app>/`)

Use when touching specific apps (blog/site/photos/team/etc.).

Test workflow:

1. Ensure app enabled in `wa-config/apps.php`.
2. Trigger changed action route in browser.
3. Validate related backend view and (if applicable) frontend output.
4. If app has CLI handlers in `lib/cli`, execute them directly:
   - `php cli.php blog reminder`
   - `php cli.php blog schedule`
5. If app has cron config (`lib/config/cron.php`), run mapped command manually once.

### D) Plugins and widgets (`wa-plugins/`, `wa-widgets/`)

Use when touching payment/shipping/auth/etc. integrations or dashboard widgets.

Test workflow:

1. Enable/attach plugin from the corresponding app settings in backend UI.
2. For external APIs, prefer sandbox/test credentials and keep debug logging on.
3. Exercise one happy path + one known error path (bad token, timeout, invalid payload).
4. Record exact input values and expected output/side effects for reproducibility.

## 4) Common cloud-agent execution pattern

For most tasks, follow this exact loop:

1. Reproduce issue with minimal steps and save commands/URLs.
2. Make smallest possible code change.
3. Re-run only high-signal checks for the touched area.
4. Add/adjust a focused automated test only if there is already a matching test pattern nearby.
5. Capture proof (terminal output and, for UI changes, screenshot/video).

## 5) How to update this skill

Whenever you discover a new reliable trick, update this file in the same PR when possible.

Keep updates short and practical:

1. Add the new step under the correct area section.
2. Include one concrete command/URL.
3. State when to use it and one failure mode it helps diagnose.
4. Remove stale steps that no longer match current code paths.

If a change introduces a new recurring setup/testing pattern, add it immediately rather than leaving it only in PR discussion.
