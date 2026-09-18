# Tutor LMS Multisite fixes — Uniwaves handoff

Living document for **this fork** and for **Themeum**. It is the checklist to replay the same Multisite patch onto the next official Tutor release.

| Item | Value |
|---|---|
| This release | **4.0.9-uniwaves** (18 Sep 2026) |
| Based on official | Tutor LMS **4.0.9** |
| Fork | https://github.com/mwenell/tutor |
| Upstream | https://github.com/themeum/tutor |
| Release branch | `multisite/v4.0.9` |
| Clean official branch | `vendor/v4.0.9` (= tag `v4.0.9`) |
| Portable patch commit | **`037852e57`** — cherry-pick this, not the later 4.0.9 overlay |
| First Multisite commit (4.0.4 line) | `5e7cae9f4` on `fix/multisite-compatibility` |
| WordPress | 7.x Multisite, PHP 7.4+ |
| Example subsite | Blog ID `7`, prefix `wp_7_` |
| Global users tables | `wp_users` / `wp_usermeta` (`$wpdb->base_prefix`) |
| Per-site Tutor tables | `wp_N_tutor_*` (`$wpdb->prefix`) |
| Themeum issue | https://github.com/themeum/tutor/issues/2825 (open) |
| Themeum PR (closed) | https://github.com/themeum/tutor/pull/2758 |
| Themeum PR target | **`dev`** only |

Official **4.0.9 does not include these Multisite fixes.** Do **not** invent fake `wp_N_users` / `wp_N_usermeta` tables.

---

## Next official version

Use this when Themeum ships `4.0.10`, `4.1.0`, etc. Replace `X.Y.Z` with the new tag.

### 1. Fetch and branch

```bash
cd /path/to/tutor
git fetch upstream --tags --prune
git checkout -B vendor/vX.Y.Z vX.Y.Z
git checkout -B multisite/vX.Y.Z vX.Y.Z
```

### 2. Replay only the Multisite commit

```bash
git cherry-pick 037852e57
```

That commit is the isolated Multisite patch (11 PHP/docs files). It is **not** the 4.0.9 security files.

If Git reports conflicts, open the conflicted file and keep:

- **Incoming (ours / official)** for unrelated edits in the same file
- **The Multisite behavior** described under [Issues 1–4](#issue-1--multisite-safe-table-name-resolution) below

Typical conflict files if Themeum touches the same areas: `helpers/QueryHelper.php`, `classes/Tutor.php` (`create_database()`), `models/WithdrawModel.php`, `classes/Template.php`.

### 3. Scan *new* official code (`v4.0.9..vX.Y.Z`)

```bash
git diff v4.0.9..vX.Y.Z -- '*.php'
```

Search the diff (and the tree) for:

| Smell | Why |
|---|---|
| `prepare_table_name()` still using only `$wpdb->prefix` | Issue 1 regresses if they rewrite the helper |
| `{$wpdb->prefix}users` or `{$wpdb->prefix}usermeta` | Must be `$wpdb->users` / `$wpdb->usermeta` |
| `QueryHelper::*( 'users'` / `'usermeta'` | OK only if `prepare_table_name()` stays patched |
| New `FOREIGN KEY` / unnamed `INDEX (` / `longtext DEFAULT` / `--` in CREATE TABLE | Issue 2 |
| New `BatchProcessor` subclasses without `can_run()` | Issue 3 |
| New `the_content` templates that query Tutor tables | Issue 4 |

If none of those appear, cherry-pick is enough.

### 4. Set the Uniwaves version string

In `tutor.php` and `readme.txt`:

- Plugin header `Version:` and `TUTOR_VERSION` → **`X.Y.Z-uniwaves`** (hyphen required)
- `readme.txt` `Stable tag:` same string
- Add a changelog bullet under `== Changelog ==`

Gulp reads `Version:` with `[\d.]+(?:-[a-zA-Z0-9]+)?`, so the zip is `tutor-X.Y.Z-uniwaves.zip`.

PHP `version_compare('X.Y.Z-uniwaves', 'X.Y.Z')` is **less than** official. If Tutor Pro refuses to load, keep `TUTOR_VERSION` at `X.Y.Z` and only change the plugin header.

### 5. Confirm the patch set

`git diff vendor/vX.Y.Z...multisite/vX.Y.Z --stat` should be the [files checklist](#files-checklist) plus version strings / this doc / tests. Not a pile of unrelated Themeum files.

### 6. Build the zip

This project expects **pnpm**. If you use npm, pin Rspack so Emotion 12 works:

```bash
export PATH="/Applications/MAMP/bin/php/php8.4.17/bin:$PATH"   # or any PHP 7.4+
composer install --no-dev   # vendor/ must exist; use a PHP binary if `composer` is missing

npm install --no-save @rspack/core@1.6.8 @rspack/cli@1.6.8
npx rspack --mode=production
```

Rspack **must** print **0 errors**. Sass `if()` deprecations are noise. JS entrypoints must be large (`tutor.js` ~125 KB, `tutor-course-builder.js` ~1 MB), not ~1.5 KB stubs.

Then:

```bash
npx gulp build
mv -f tutor-X.Y.Z-uniwaves.zip /path/to/builds/
```

If Rspack 1.7+ is pulled (`swc_core` 59) with `@swc/plugin-emotion` 12, you get “failed to invoke plugin”. Pin 1.6.8 or upgrade the Emotion plugin to a `swc_core` 59-compatible release.

Official 4.0.9 removed the `@TutorProQuiz` compile-time alias. Do not reintroduce a sibling `../tutor-pro` requirement.

### 7. Smoke-test on Multisite (no course catalog required)

On a **subsite** (not Network Admin, not blog 1):

1. Install/replace the zip, network-activate.
2. Watch the **real** PHP log (DDEV: `ddev exec tail -n 80 wp-content/debug.log` — the Mac `debug.log` may be empty/stale).
3. Load any front/admin URL and wait for WP-Cron, or run `wp cron event run quiz_attempt_migrator --url=https://subsite.example/`.
4. **Fail (official):** `Table '….wp_N_tutor_quiz_attempts' doesn't exist` from `QueryHelper`.
5. **Pass (this fork):** no that fatal; no `wp_N_wp_users` / `wp_N_users`.
6. Optional: Tutor LMS → Tools → Rest API (hits `usermeta` through QueryHelper). Optional native ecommerce: subsite Dashboard → Orders badge.

---

## For Themeum developers

Small, generic Multisite patch. Not a site-specific workaround.

### Suggested PR order (to `dev`)

1. **Issue 1** — `prepare_table_name()` + ValidationHelper / WithdrawModel + unit tests  
2. **Issue 2** — dbDelta schema cleanup in `Tutor::create_database()` + Upgrader  
3. **Issue 3** — `BatchProcessor::can_run()`  
4. **Issue 4** — REST `the_content` skip + CartModel lazy create  

Issues 2 and 4 are coupled (FK-free schemas so subsite `create_database()` can succeed). 1 and 3 are independent.

### Summary

| # | Status in this fork | Official 4.0.9 | Problem |
|---|---|---|---|
| 1 | Fixed | **Unfixed** | Blog prefix on global `users` / `usermeta` → `wp_7_usermeta`, `wp_7_wp_users` |
| 2 | Fixed | **Unfixed** | Unnamed `INDEX`, `--` comments, TEXT defaults, `FOREIGN KEY`s; FK **names unique per database** so subsite `CREATE TABLE` fails |
| 3 | Fixed | **Unfixed** | Cron `quiz_attempt_migrator` fatals when `wp_N_tutor_quiz_attempts` is missing |
| 4 | Fixed | **Unfixed** | Site Editor / Patterns REST runs cart/checkout templates → missing `wp_N_tutor_carts` |

### Verified in the wild (Uniwaves, official 4.0.8)

```text
Table 'db.wp_2_tutor_quiz_attempts' doesn't exist
made by wp-cron.php → quiz_attempt_migrator → QueryHelper::get_count
PHP Fatal error: Uncaught Exception in helpers/QueryHelper.php
```

GitHub #2825 is the same class of bug via the Orders admin badge: `INNER JOIN wp_78_wp_users`.

### Coding rules for this patch

- Use `$wpdb->users`, `$wpdb->usermeta`, `$wpdb->prefix`, `$wpdb->base_prefix`. Never hardcode `wp_`.
- Single-site must stay: `users` → `{prefix}users`.
- Do not create per-blog copies of WordPress global tables.
- Do not put InnoDB `FOREIGN KEY` in `dbDelta()` strings on Multisite (constraint name collision).
- `can_run()` must **not** mark a migrator complete when tables are absent (they may appear later).
- PHPDoc `@since`, WPCS, `Input::` for request data, `$wpdb->prepare()` / QueryHelper for SQL.

### Unit tests

```bash
vendor/bin/phpunit --filter QueryHelperTest
```

| Path | What |
|---|---|
| `tests/phpunit/QueryHelperTest.php` | `test_prepare_table_name_multisite_globals()`, `test_prepare_table_name_single_site()` |
| `tests/bootstrap.php` | Existing WP test bootstrap |
| `phpunit.xml.dist` | Suite `query-helper-test` |

Assert never: `wp_7_users`, `wp_7_usermeta`, `wp_7_wp_users`, `wp_7_wp_usermeta`.

---

## Issue 1 — Multisite-safe table name resolution

### Root cause

`QueryHelper::prepare_table_name()` treated every table as blog-scoped:

```php
$table_prefix = self::get_table_prefix(); // $wpdb->prefix, e.g. wp_7_
if ( strpos( $table_name, $table_prefix ) !== 0 ) {
    $table_name = $table_prefix . $table_name;
}
```

| Input | Wrong (blog 7) | Correct |
|---|---|---|
| `usermeta` | `wp_7_usermeta` | `wp_usermeta` |
| `$wpdb->users` (`wp_users`) | `wp_7_wp_users` | `wp_users` |
| `users u` / `users AS u` | `wp_7_users u` | `wp_users u` |
| `tutor_orders` / `tutor_orders o` | `wp_7_tutor_orders` | OK |
| Already `wp_7_tutor_orders` | OK | OK |

Call paths (fix **once** in QueryHelper):

- `classes/Utils.php` → `QueryHelper::get_count( 'usermeta', … )`
- `models/OrderModel.php` → join `"{$wpdb->users} u"` (Orders menu badge)
- `models/WithdrawModel.php` / `UserModel.php`
- `restapi/RestAuth.php`, Tools → Rest API → `$wpdb->usermeta`

### Fix — `helpers/QueryHelper.php`

Rewrite `prepare_table_name( string $table_name )`:

1. `trim`; split optional alias with `/^(\S+)(\s+(?:AS\s+)?\S+)$/i`; keep alias text exact.
2. Validate base as `[A-Za-z0-9_]+`; if invalid, return original string.
3. If base starts with `$wpdb->prefix` → keep.
4. If base ∈ `$wpdb->global_tables` (and Multisite `$wpdb->ms_global_tables`) → `$wpdb->{$name}` or `$wpdb->base_prefix . $name`.
5. If base equals a known global full name → keep.
6. If base starts with `$wpdb->base_prefix` → keep (no double-prefix).
7. Else prepend `$wpdb->prefix`.
8. Reattach alias.

### Related call sites

| File | Change |
|---|---|
| `helpers/ValidationHelper.php` | `has_record()`: do not prepend `$wpdb->prefix` locally; pass the table into QueryHelper only. |
| `models/WithdrawModel.php` | `FROM {$wpdb->prefix}users` → `FROM {$wpdb->users}`. |
| `classes/Tutor.php` | Prefer `$wpdb->users` over `$wpdb->prefix . 'users'` where users are referenced. |

---

## Issue 2 — dbDelta-compatible CREATE TABLE schemas

`dbDelta()` in `Tutor::create_database()`:

| Symptom | Cause |
|---|---|
| `ADD KEY `` (`course_id`)` | Unnamed `INDEX (course_id)` |
| `CHANGE COLUMN … -- comment` | Inline `--` comments |
| TEXT/BLOB can't have default | `answer_explanation longtext DEFAULT ''` |
| `ADD COLUMN CONSTRAINT fk_…` | `CONSTRAINT … FOREIGN KEY` in CREATE TABLE |
| `Duplicate foreign key constraint name 'fk_tutor_cart_user_id'` | InnoDB FK names are unique **per database**; main site blocks subsite |

### Fix — `classes/Tutor.php` (`create_database()`)

1. `INDEX (col)` → `KEY col (col)`.
2. Remove inline `-- …` comments. Keep `COMMENT '…'` if needed.
3. Drop `DEFAULT ''` / `DEFAULT NULL` on TEXT/BLOB.
4. **Remove all** `CONSTRAINT … FOREIGN KEY …`. Keep `KEY` indexes. Enforce relations in PHP.

| Table | Constraint name(s) to remove |
|---|---|
| `tutor_ordermeta` | `fk_tutor_ordermeta_order_id` |
| `tutor_order_items` | `fk_tutor_order_item_order_id` |
| `tutor_coupon_applications` | `fk_tutor_coupon_application_coupon_code` |
| `tutor_coupon_usages` | `fk_tutor_coupon_usage_coupon_code`, `fk_tutor_coupon_usage_user_id` |
| `tutor_carts` | `fk_tutor_cart_user_id` |
| `tutor_cart_items` | `fk_tutor_cart_item_cart_id`, `fk_tutor_cart_item_course_id` |

### Fix — `classes/Upgrader.php` (`upgrade_to_3_8_0()`)

Remove `CONSTRAINT fk_tutor_itemmeta FOREIGN KEY …` from `tutor_order_itemmeta`.

### Recovery after deploy

```bash
wp --url=<subsite-url> eval 'TUTOR\Tutor::create_database();'
```

---

## Issue 3 — Migration cron fatal without Tutor tables

Network-activated Tutor loads on every blog. Unfinished migrators run via WP-Cron:

```text
wp-cron.php → quiz_attempt_migrator → BatchProcessor::process_batch
  → QuizAttemptMigrator::get_total_items → QueryHelper::get_count( 'tutor_quiz_attempts' )
```

### Fix

**`migrations/BatchProcessor.php`** — add `can_run()` (default `true`). `schedule()` and `process_batch()` return early if false. Do **not** mark complete.

**`migrations/QuizAttemptMigrator.php`** — `can_run()` = `QueryHelper::table_exists( 'tutor_quiz_attempts' )`. Guard `get_total_items()` / `get_items()`.

**`migrations/ProcessByWcMigrator.php`** — same with `tutor_earnings`.

Optional later: on network activation, `create_database()` per blog via `switch_to_blog`.

---

## Issue 4 — Missing cart tables + Site Editor / REST

1. Subsite tables never created (Issue 2).
2. Site Editor / Patterns REST applies `the_content` → `Template::convert_static_page_to_template` → cart → `CartModel::get_cart_items`.

`wp_N_tutor_carts` is the correct Multisite name.

### Fix — `classes/Template.php`

After the `wp_head` guard in `convert_static_page_to_template()`:

```php
if ( defined( 'REST_REQUEST' ) && REST_REQUEST ) {
    return $content;
}
```

WordPress core sets `display_errors` off for REST, so this often appears only in `debug.log`.

### Fix — `models/CartModel.php`

Before querying in `get_cart_items()`: if `tutor_carts` is missing, call `Tutor::create_database()` once; if still missing, return an empty cart (no exception).

Requires Issue 2 so lazy create can succeed.

---

## Files checklist

| File | Issues | Change |
|---|---|---|
| `helpers/QueryHelper.php` | 1 | Multisite-safe `prepare_table_name()` |
| `helpers/ValidationHelper.php` | 1 | `has_record()` via QueryHelper only |
| `models/WithdrawModel.php` | 1 | `{$wpdb->users}` in raw SQL |
| `classes/Tutor.php` | 1–2 | dbDelta-safe schemas; no FKs / unnamed INDEX / `--` / TEXT defaults |
| `classes/Upgrader.php` | 2 | Remove FK from `order_itemmeta` |
| `migrations/BatchProcessor.php` | 3 | `can_run()` gate |
| `migrations/QuizAttemptMigrator.php` | 3 | Require `tutor_quiz_attempts` |
| `migrations/ProcessByWcMigrator.php` | 3 | Require `tutor_earnings` |
| `classes/Template.php` | 4 | Skip page→template conversion on `REST_REQUEST` |
| `models/CartModel.php` | 4 | Lazy create + empty cart if table missing |
| `tests/phpunit/QueryHelperTest.php` | 1 | Multisite + single-site `prepare_table_name()` cases |

---

## Compatibility / non-goals

- Preserve single-site table naming.
- Custom DB prefixes via `$wpdb` only.
- Do not keep MySQL FKs in dbDelta schemas on Multisite.
- Fork display version `X.Y.Z-uniwaves`; keep Pro-facing `TUTOR_VERSION` at `X.Y.Z` if addons compare versions strictly.

---

## Version history

| Fork | Official base | How |
|---|---|---|
| 4.0.4 Multisite | 4.0.4 | Original patch (`5e7cae9f4`) |
| `multisite/v4.0.8` | 4.0.8 | Cherry-pick `5e7cae9f4` → **`037852e57`** (auto-merge). Kept 4.0.8 WithdrawModel unserialize, `Template::get_site_shell_data()`, `tutor_customers` named KEYs, `get_withdrawals_history()` join on `$wpdb->users AS user_tbl`. |
| **`multisite/v4.0.9`** | 4.0.9 | Checked out official 4.0.9’s 16 security/hardening files onto `multisite/v4.0.8`. **Zero overlap** with `037852e57`. Version string `4.0.9-uniwaves`. |

4.0.9 official delta (16 files, +136/−27): XSS / open-redirect hardening, `User::can_view_user_profile()`, lesson delete / course reorder post-type checks, runtime `window.TutorCore.drawOnImage` instead of `@TutorProQuiz`. No QueryHelper / dbDelta / migrator / Template REST / CartModel changes.
