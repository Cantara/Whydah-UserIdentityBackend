---
name: whydah-uib-flyway-multi-dialect-migrations
description: Explains how to add or change a Flyway SQL migration in Whydah-UserIdentityBackend across its four parallel dialect directories (hsqldb/mariadb/mysql/postgresql) and the SQL-Server-is-pre-initialized carve-out in DatabaseMigrationHelper. Use this when adding a schema change to UIB, when a migration seems to run on hsqldb tests but not against MySQL/MariaDB/PostgreSQL, or when deciding whether a SQL Server deployment needs a migration file at all.
---

# Flyway migrations across UIB's 4 dialects

UIB does not have one migration history — it has four, one per supported JDBC driver, each
living in its own directory and versioned independently. There is no tooling that keeps them
in sync; the only thing enforcing "the same logical change in each dialect" is developer
discipline.

## Where migrations live, and who picks the directory

`src/main/resources/db/migration/{hsqldb,mariadb,mysql,postgresql}/`

`DatabaseMigrationHelper` (`src/main/java/net/whydah/identity/dataimport/DatabaseMigrationHelper.java`,
lines 26–60) picks the location by doing a case-insensitive substring match on
`dataSource.getDriverClassName()`:

- contains `"hsqldb"` → `db/migration/hsqldb`
- contains `"mysql"` → `db/migration/mysql`
- contains `"mariadb"` → `db/migration/mariadb`
- contains `"postgresql"` → `db/migration/postgresql`
- else, if `dbUrl` contains `"sqlserver"` → **no Flyway location is configured at all.**
  `flyway` stays `null` and the constructor just logs
  `"Expecting the MS SQL database to be pre-initialized with the latest schema. Automatic
  database migration is not supported."` (line 56). There is no `db/migration/sqlserver`
  directory — don't create one expecting it to be picked up; nothing wires it in. SQL Server
  schema changes have to be applied to that pre-initialized database by hand, outside Flyway.
- else → throws `RuntimeException("Unsupported database driver found in configuration - ...")`.

Each `if` branch builds its own `FluentConfiguration` → `new Flyway(...)`, so the four engines
really are four independent `Flyway` instances with independent schema-history tables, only
ever pointed at one `locations(...)` each.

A harmless but confusing leftover: inside the `postgresql` branch (line 53) there's an unused
local `org.hsqldb.jdbc.JDBCDriver jdbcDriver;` declaration. It's dead code, never assigned or
read — it does not mean PostgreSQL falls back to the HSQLDB driver.

## `upgradeDatabase()` swallows failures

`upgradeDatabase()` (lines 68–76) calls `flyway.migrate()` inside a try/catch on
`FlywayException` that only logs the error — the `throw new RuntimeException(...)` is commented
out (line 74). A migration that is broken for one dialect (bad SQL, checksum mismatch, out-of-order
version) will **not** crash startup; the app keeps running against whatever schema state it had
before the failed migration. Don't rely on "the app started fine" as evidence a new migration
actually applied on every dialect — check the Flyway log line
`"Upgrading database with url=... using migration files from ..."` or query the dialect's
`flyway_schema_history` table directly.

## Naming convention — and where it's already broken

Flyway's default pattern is `V<version>__<description>.sql` (double underscore after the
version). Every file in `hsqldb/`, `mariadb/` and `postgresql/` follows this. **Two files in
`mysql/` don't:** `V1_1_0_appModelJson.sql` and `V1_1_1_biggerRolevalues.sql` use a single
underscore, unlike every other migration in the repo (including the `mysql` dir's own later
files, e.g. `V1_1_2__ddl_useridentity_table.sql`). Don't copy that pattern for a new mysql
migration — use the standard double-underscore form like the rest of the tree.

## Version numbers are per-dialect, not a shared key

The same logical change gets a **different version number in each dialect**, because each
dialect's migration history grew independently and some changes only ever applied to one of
them. As of this checkout:

| Logical change | hsqldb | mariadb | mysql | postgresql |
|---|---|---|---|---|
| ddl | V1_0_0 | V1_0_0 | V1_0_0 | V1_0_0 |
| extra bootstrap (hsqldb only) | V1_0_1 | — | — | — |
| appModelJson | V1_1_0 | V1_1_0 | V1_1_0 (single `_`) | V1_1_0 |
| biggerRolevalues | V1_1_1 | V1_1_1 | V1_1_1 (single `_`) | V1_1_1 |
| ddl_useridentity_table | V1_1_2 | V1_1_2 | V1_1_2 | V1_1_2 |
| ddl_userIndexOnRoles (postgresql only) | — | — | — | V1_1_3 |
| add_reset_salt | V1_1_3 | V1_1_3 | V1_1_3 | **V1_1_4** |
| normalize_placeholder_names | V1_1_4 | V1_1_4 | **missing** | **V1_1_5** |

Two concrete consequences:

1. **mysql is behind the other three** — it never got `normalize_placeholder_names` (no
   `V1_1_*__normalize_placeholder_names.sql` exists under `mysql/` at all) or an equivalent of
   the `ddl_userIndexOnRoles` index. Don't assume "it exists in 3 of the 4 dirs, so it's safe to
   skip the 4th" — check explicitly; mysql already has at least one silently-missing migration.
2. When you add a new migration, **compute the next version number separately per dialect** —
   it's whatever is one past that dialect's own highest existing `V*` file, not a single number
   you reuse across all four directories. Use the same `__description` suffix in all four
   filenames so the logical change is still greppable as a set, even though the leading version
   differs.

## Dialect-specific SQL you'll actually have to write differently

These directories are not copy-paste of the same SQL with a search-and-replace — syntax differs
per engine. Two real examples from the existing migrations:

- Dropping a table "if it exists" is spelled differently:
  - HSQLDB (`V1_0_1__appModel.sql`): `DROP TABLE Roles IF EXISTS;` (postfix `IF EXISTS`)
  - PostgreSQL (`V1_1_0__appModelJson.sql`): `DROP TABLE IF EXISTS Roles;` (prefix `IF EXISTS`)
- An inline `UNIQUE` column constraint vs. a separate table-level constraint for the same
  column, in the two `V1_1_2__ddl_useridentity_table.sql` files:
  - PostgreSQL: `username varchar(255) NOT NULL UNIQUE,`
  - HSQLDB: `username varchar(255) NOT NULL,` ... `UNIQUE (username)` as a trailing
    table constraint.

A migration that is pure DML with no engine-specific syntax (like
`normalize_placeholder_names.sql`'s `UPDATE ... WHERE ... IN (...)`) can be byte-identical
across dialects — confirmed by diffing the hsqldb/mariadb/postgresql copies, which really are
identical. Only DDL needs per-dialect rewriting.

## What CI actually exercises

Tests go through `Main.initBasicDataSource()` / `DatabaseMigrationHelper`, but
`src/test/resources/useridentitybackend-test-override.properties` hardcodes
`roledb.jdbc.driver=org.hsqldb.jdbc.JDBCDriver` and `roledb.jdbc.url=jdbc:hsqldb:mem:role`. **Only
the `hsqldb/` migration set is run by the unit test suite.** Adding a migration that compiles
and passes tests tells you nothing about whether the mariadb/mysql/postgresql versions are even
present, let alone syntactically valid — there is no automated check against those three
engines in this repo. If you need to verify a non-hsqldb migration, you have to point a real
instance of that engine at the directory and run Flyway (or at minimum eyeball the SQL) yourself.

## Checklist for adding a new migration

1. Pick the next version number **per dialect** (see table above — they diverge).
2. Write (up to) four files, one per `db/migration/{hsqldb,mariadb,mysql,postgresql}/`, same
   `__description` suffix, version numbers chosen independently per directory.
3. Use the double-underscore `V<version>__<description>.sql` pattern — don't follow mysql's two
   legacy single-underscore files.
4. Write real per-dialect DDL syntax (don't assume postgres/mysql/mariadb/hsqldb agree on
   `IF EXISTS` placement, inline vs. table-level constraints, etc.) — pure DML migrations can
   usually stay byte-identical.
5. Decide explicitly whether SQL Server needs anything — if so, it is **not** handled by Flyway
   at all; that schema is expected pre-initialized, per `DatabaseMigrationHelper`'s `sqlserver`
   branch, so coordinate the change out-of-band.
6. Remember only hsqldb gets exercised by the test suite — manually check (or ask someone who
   can run) the other three engines before assuming the migration is correct everywhere.
