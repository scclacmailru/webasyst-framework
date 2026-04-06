# AGENTS.md

## Cursor Cloud specific instructions

### Product overview
Webasyst is an open-source PHP framework for building web apps with a password-protected backend and a public frontend. The codebase is a traditional LAMP-stack monolithic PHP application — no microservices, no Docker, no bundler.

### Required services
| Service | Purpose |
|---------|---------|
| PHP 8.x (CLI + required extensions) | Application runtime |
| MySQL 8.0 | Database (database name: `wa`, user: `root`, no password) |

### Starting services

**MySQL:**
```
sudo mkdir -p /var/run/mysqld && sudo chown mysql:mysql /var/run/mysqld
sudo mysqld --user=mysql &
sleep 2
sudo chmod 755 /var/run/mysqld/
```

**PHP dev server:**
```
cd /workspace && php -S 0.0.0.0:8080 2>&1
```

The backend is accessible at `http://localhost:8080/index.php/webasyst/`. The admin credentials are `admin` / `admin123`.

### Critical: PHP 8.1+ mysqli compatibility
PHP 8.1+ changed `mysqli` default error reporting to throw `mysqli_sql_exception` on errors. The Webasyst framework uses `@` to suppress query errors and check return values, which breaks in PHP 8.1+. A workaround is in place: `/etc/php/8.3/prepend.php` calls `mysqli_report(MYSQLI_REPORT_OFF)` via `auto_prepend_file` in `/etc/php/8.3/cli/conf.d/99-webasyst.ini`.

### Config files
Configuration files in `wa-config/` are created from `.example` templates and are gitignored by `wa-config/.gitignore`. The key files:
- `db.php` — database credentials (host, user, password, database)
- `config.php` — general settings (debug mode, mod_rewrite, etc.)
- `apps.php` — which apps are enabled
- `SystemConfig.class.php` — bootstrap config

### Framework initialization (first run)
On first boot after creating config files and DB, tables are auto-created by calling:
```php
mysqli_report(MYSQLI_REPORT_OFF);
require_once 'wa-config/SystemConfig.class.php';
$wa = waSystem::getInstance(null, new SystemConfig('backend'));
$wa2 = waSystem::getInstance('webasyst', null, true);
```

### No linter/test suite
This codebase has no built-in linter, automated test suite, or build step. The dev workflow is: edit PHP files, reload in browser. There is no `composer.json`, `package.json`, `Makefile`, or CI configuration.

### PHP built-in server limitation
The PHP built-in server does not support Apache-style `mod_rewrite`. Set `'mod_rewrite' => false` in `wa-config/config.php` so the framework uses `index.php/` URL prefixes instead of clean URLs.
