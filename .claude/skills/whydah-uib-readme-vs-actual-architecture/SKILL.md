---
name: whydah-uib-readme-vs-actual-architecture
description: Explains that the committed README.md's "Installation" section describes an embedded-LDAP setup (ldap.embedded=true, ldap.primary.url, ldap.primary.admin.*) that is dead/unused config — UIB's real identity store is RDBMS (Flyway-migrated, via roledb.jdbc.* / BasicDataSource) plus Lucene search indexes, with zero LDAP code path. Use this before following README.md's install instructions literally, before adding or trusting any ldap.* property, or when confused about why an ldap.* setting in a properties file has no effect.
---

# UIB's README describes LDAP; the real backend is RDBMS + Lucene

`README.md`'s "Installation" section tells you to create a properties file containing
`ldap.embedded=true`, `ldap.embedded.port`, `ldap.primary.url`, `ldap.primary.admin.principal`,
`ldap.primary.admin.credentials`, `ldap.primary.uid.attribute`, etc. **None of these keys are
read anywhere in the codebase.** Treat that whole block as historical/aspirational, not a setup
guide.

## How to verify this yourself in under a minute

```bash
grep -rn '"ldap\.' src/main/java          # no hits — no code reads any ldap.* property
grep -i ldap pom.xml                      # no hits — no LDAP client dependency at all
```

The only `ldap` hits in `src/main/java` are comments/class-doc leftovers from a past migration:
- `UserIdentityWithAutomaticPasswordGeneration.java:9` — "Helperclass during transition from LDAP to DB"
- `UserIdentityConverter.java:4` — same comment
- `PasswordResource.java:211` — `// TODO KCG: this should be looked at after we now have removed ldap`

So the migration away from LDAP already happened and was never backed out of the README.
There's even a leftover LDIF seed file, `src/main/resources/prodInitData/ldap/default-users.ldif`,
sitting unused in the tree — don't mistake its presence for evidence an LDAP path exists.

## What actually boots the identity store

`Main.start(ConstrettoConfiguration config)` (`src/main/java/net/whydah/identity/Main.java`) does,
in order:

1. `initLucene(config)` — reads `lucene.usersdirectory` / `lucene.applicationsdirectory`, creates
   those directories. Backs `LuceneUserIndexer`/`LuceneUserSearch`
   (`src/main/java/net/whydah/identity/user/search/`).
2. `initRoleDB(config)` → `initBasicDataSource(config)` — builds an Apache Commons DBCP
   `BasicDataSource` straight from `roledb.jdbc.driver` / `roledb.jdbc.url` / `roledb.jdbc.user` /
   `roledb.jdbc.password`. This is the real identity/role store, read via
   `RDBMSUserIdentityDao` (`src/main/java/net/whydah/identity/user/identity/RDBMSUserIdentityDao.java`).
3. Still inside `initRoleDB`, it collects every config key prefixed `flyway.` and hands it to
   `new DatabaseMigrationHelper(dataSource, flywayConfigMap).upgradeDatabase()` — Flyway runs
   dialect-specific SQL from `src/main/resources/db/migration/{hsqldb,mariadb,mysql,postgresql}/`
   (picked by substring-matching the JDBC driver class name; see the
   `whydah-uib-flyway-multi-dialect-migrations` skill for the directory-selection and SQL-Server
   carve-out details — this skill doesn't repeat that).
4. If `import.enabled=true`, `IamDataImporter` populates both the RDBMS and the Lucene index from
   CSV/JSON (`import.usersource`, `import.rolemappingsource`, etc.) — not from any `.ldif` file.

No step touches LDAP. There is no `ldap.embedded` flag anywhere to check, no embedded directory
server, nothing.

## The real config file names also don't match the README

The README's install steps invent a file called `useridentitybackend.TEST.properties`. The
code actually loads, in `Main.main`:

```java
.addResource(Resource.create("classpath:useridentitybackend.properties"))
.addResource(Resource.create("file:./useridentitybackend_override.properties"))
```

i.e. a packaged `src/main/resources/useridentitybackend.properties` (ships with working HSQLDB
defaults — `roledb.jdbc.driver=org.hsqldb.jdbc.JDBCDriver`, Postgres/MariaDB lines present but
commented out) overlaid by an **underscore**-named `useridentitybackend_override.properties` in
the working directory at runtime.

Don't confuse that runtime override filename with the repo-root file
`useridentitybackend.override.properties` (**dot**, not underscore) — that one is a template
copied into place by `Main.copyConfig()` (`FileUtils.copyFiles(...)`, called before Constretto
even builds its config), not the file Constretto itself opens by that exact name. If you're
chasing "why isn't my override property taking effect," check which of the two names—and which
directory (classpath vs `./`)—your file actually landed in before suspecting LDAP config at all.

## Practical rule

If you're setting up UIB from scratch and the README's LDAP block doesn't seem to do anything:
that's expected, not a bug in your setup. Go straight to `roledb.jdbc.*` + `lucene.*directory` +
(if you need a schema change) the Flyway migration directories instead of debugging LDAP
connectivity.
