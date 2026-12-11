---
name: whydah-uib-seed-data-bootstrap-formats
description: Explains why the UIB bootstrap importer reads users/organizations/rolemappings as naive comma-split CSV but applications as JSON, why the three CSV importers don't fail the same way on a bad line, and why prodInitData/ and testdata/ are two genuinely different (not mirrored) datasets feeding the same importer classes under different Constretto profiles. Use when adding or editing a row in prodInitData/ or testdata/, when import.enabled=true silently imported zero or wrong rows, or when writing/debugging an import.*source config value for a new profile.
---

# UIB Seed Data: CSV/JSON Split and the Two Bootstrap Datasets

`IamDataImporter.importIamData()` (`src/main/java/net/whydah/identity/dataimport/IamDataImporter.java:81-86`)
runs four imports in a fixed order: applications → organizations → users → role mappings.
All four read from `import.<x>source` config keys, but the four importer classes behind them
do not treat their input the same way.

## 1. CSV for three entities, JSON for one — and the choice is a string check, not content sniffing

`users.csv`, `organizations.csv`, `rolemappings.csv` are always CSV. `applications.json` is
normally JSON, but `IamDataImporter.importApplications()` (lines 127-146) picks the parser by
suffix, not content:

```java
if (applicationsImportSource.endsWith(".csv")) {
    new ApplicationImporter(applicationService).importApplications(ais);
} else {
    new ApplicationJsonImporter(applicationService, config).importApplications(ais);
}
```

So `ApplicationImporter` (CSV) exists and works, but every shipped profile (default,
`@IDE`, `@DEV`, `@CI` — see `src/main/resources/useridentitybackend.properties`) points
`import.applicationssource` at a `.json` file, so `ApplicationImporter` is dead code in
practice. If you ever repoint `import.applicationssource` at a `.csv` file expecting it to be
rejected or auto-converted, it won't be — it silently switches importer classes.

`ApplicationJsonImporter.importApplications()` reads the whole stream into one string
(concatenating lines, so no trailing newlines survive) and hands it to
`ApplicationMapper.fromJsonList(...)` (from the Whydah-Admin-SDK `Application` type) in one
shot — a single JSON syntax error anywhere in the file throws and aborts the *entire*
applications import, nothing partial gets created.

## 2. The three CSV importers don't fail the same way on a bad line

All three split lines with plain `line.split(",")` — no quoting, no escaping, and `#`-prefixed
lines are treated as comments and skipped. A value containing a literal comma will silently
shift every field after it. But what happens to a short/malformed line differs:

| Importer | Behavior on a line with too few fields |
|---|---|
| `WhydahUserIdentityImporter.validateLine()` (`WhydahUserIdentityImporter.java:97-101`) | **throws** `RuntimeException` → aborts, zero users from that file get imported |
| `OrganizationImporter.validateLine()` (`OrganizationImporter.java:72-76`) | **throws** `RuntimeException` → aborts, zero organizations imported |
| `RoleMappingImporter.parseRoleMapping()` (`RoleMappingImporter.java:53-55`) | **logs a warning and skips just that line** — the rest of the file still imports |

The thrown exceptions don't crash the app: `IamDataImporter` wraps each of the four imports in
its own try/catch (`importUsers`, `importOrganizations`, `importRoleMappings`,
`importApplications`, lines 88-146) and just logs `"Error in importing ..."`. The practical
effect: one bad line in `users.csv` or `organizations.csv` means that whole file imports
**nothing**, with only a log line to tell you — nothing in the HTTP API or Lucene index will
complain. A bad line in `rolemappings.csv` just quietly drops that one mapping.

## 3. `users.csv` holds cleartext passwords, by design

The password column in `users.csv` (field index 2, see `WhydahUserIdentityImporter`'s
`PASSWORD = 2`) is cleartext — e.g. `useradmin, useradmin, useradmin42, ...`. It's only hashed
to BCrypt on import, via `UserIdentityConverter`/`BCryptService` inside
`WhydahUserIdentityImporter.saveUsersToDB()`. Never put a real credential in a seed file; this
is a plaintext-password file by construction, not an oversight.

## 4. `prodInitData/` and `testdata/` are not kept in sync — they're two different datasets

- `src/main/resources/prodInitData/{users.csv,organizations.csv,rolemappings.csv,applications.json}`
- `src/test/resources/testdata/{users.csv,organizations.csv,rolemappings.csv,applications.json}`

Both sets feed the exact same four importer classes above — nothing in the code enforces or
checks that they're parallel. Diffing them confirms they are not: `testdata/users.csv` has a
different user list (adds `test.me@example.com`, `change.me@example.com`, drops nobody, and
even changes `useradmin`'s email domain from `whydah.net` to `getwhydah.com`);
`testdata/organizations.csv` and `prodInitData/organizations.csv` reference *different
application IDs entirely* (`100` vs `2010`/`2110`/...); `applications.json` differs in app
names, field sets (`whydahUASAccess` appears only in prod's app `100`), and ordering. Treat
`testdata/` as its own hand-maintained fixture set for tests/dev, not a trimmed copy of prod —
editing one does not update the other, and there's no generator or diff check between them.

## 5. The same `testdata/` files are reached by two different mechanisms, and that's config-profile-dependent

`IamDataImporter.openInputStream()` (lines 149-159) always tries the filesystem first, then
falls back to the classpath:

```java
if (FileUtils.localFileExist(importSource)) {       // new File(importSource).exists(), relative to CWD
    is = FileUtils.openLocalFile(importSource);
} else {
    is = FileUtils.openFileOnClasspath(importSource); // ClassLoader.getResourceAsStream(importSource)
}
```

The Constretto profiles in `src/main/resources/useridentitybackend.properties` exploit this
differently for the *same physical files* under `src/test/resources/testdata/`:

| Profile (`-DCONSTRETTO_TAGS=...`) | `import.usersource` value (line) | How it resolves |
|---|---|---|
| default / no tag | `prodInitData/users.csv` (43) | classpath (not a real path from most CWDs) |
| `IDE` — "running from IDE" (71-77) | `src/test/resources/testdata/users.csv` (74) | **filesystem**, because IDE run configs have CWD = repo root, so the full relative path exists on disk |
| `DEV` — "running from jar file" (80-86) | `testdata/users.csv` (83) | **classpath**, because `src/test/resources/` is only on the classpath, not a real path from the jar's CWD |
| `CI` — unit/automated tests (89-98) | `testdata/users.csv` (97) | same as `DEV`: classpath |

If you add a new profile or a new local override and get the path style wrong for how that
profile is actually launched (e.g. give a `CI`-style bare `testdata/...` path to something run
as a plain IDE process, or vice versa), the importer doesn't error loudly — `openLocalFile`
throws only if the filesystem path truly doesn't exist, and `openFileOnClasspath` throws only
if the classpath resource is missing; whichever one is tried first and "succeeds" wins, so a
mismatch surfaces as wrong/stale data being imported, not as a config error.

`useridentitybackend.override.properties` at the repo root follows the default/`@DEV` pattern
(points at `prodInitData/...`) and is the one loaded by the Docker image per its own comment
("Used in docker files so do not delete").
