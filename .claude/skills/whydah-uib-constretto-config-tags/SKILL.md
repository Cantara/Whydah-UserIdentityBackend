---
name: whydah-uib-constretto-config-tags
description: Explains how Constretto resolves the @DEV./@CI./@IDE. tag-prefixed overrides inside UIB's properties files, how CONSTRETTO_TAGS activates them, the dot-vs-underscore override-filename trap, and why the DEFCON property in useridentitybackend.properties is actually unused by UIB's own code. Use when editing useridentitybackend.override.properties or src/main/resources/useridentitybackend.properties, when a config override doesn't seem to take effect, or when setting -DCONSTRETTO_TAGS=... for a run mode.
---

# Constretto config tags in UIB

## Two resources, loaded in a fixed order

`Main.java` builds the Constretto config from exactly two resources, in this order (`src/main/java/net/whydah/identity/Main.java:57-62`):

```java
new ConstrettoBuilder()
    .createPropertiesStore()
    .addResource(Resource.create("classpath:useridentitybackend.properties"))
    .addResource(Resource.create("file:./useridentitybackend_override.properties"))
    .done()
    .getConfiguration();
```

The webapp/WAR path wires up the identical pair, same order (`src/main/resources/context.xml:16-17`):

```xml
<constretto:resource location="classpath:useridentitybackend.properties"/>
<constretto:resource location="file:./useridentitybackend_override.properties"/>
```

The second resource is added later, so a key set there wins over the same key in the base `useridentitybackend.properties`. This is the whole point of the override file — it's not optional plumbing, it's the only sanctioned way to change a running instance's config without rebuilding the jar.

## The dot-vs-underscore trap

Two filenames look interchangeable and are not:

- **`useridentitybackend.override.properties`** (dot before "override") — sits at the **repo root**, is committed to git, and is a worked example full of `@DEV.` entries (lucene/roledb paths, import sources). Nothing at runtime loads a file by this name.
- **`useridentitybackend_override.properties`** (underscore before "override") — this is the literal name Constretto opens, via `file:./...`, i.e. relative to the **process's current working directory** at launch, not the repo root. It's listed in `.gitignore` (`/useridentitybackend_override.properties`) because it's meant to be a local, untracked, per-machine file. The packaged template at `src/main/resources/useridentitybackend_override.properties` is effectively empty — just `# See config_examples for available properties to override`.

If you edit the root dot-file expecting a running UIB to pick it up, nothing happens. To actually override something, copy/rename it to `useridentitybackend_override.properties` in the directory you launch the jar from (the same directory `Main.copyConfigExamples()`/`copyConfig()` populate with `config_examples/` and `config/` on startup).

## Tag-prefixed keys: `@TAG.key=value`

Inside either properties file, a line like

```properties
@DEV.import.enabled=true
@DEV.import.usersource=prodInitData/users.csv
```

only applies when `DEV` is one of the currently active tags; otherwise a plain `import.enabled=...` line, if present, applies instead. `src/main/resources/useridentitybackend.properties` documents this inline, directly above each block:

- `@IDE.` (line ~73) — "Embedded mode, running from IDE" / `set -DCONSTRETTO_TAGS=IDE`
- `@DEV.` (line ~82) — "Embedded mode, running from jar file" / `set -DCONSTRETTO_TAGS=DEV`
- `@CI.` (line ~92) — "Continuous integration mode, used for unit/automated tests" / `set -DCONSTRETTO_TAGS=CI` (or `CI,NO_SECURITY_FILTER`)

The root-level example override file carries its **own** `@DEV.` section (`useridentitybackend.override.properties:9-16`: `@DEV.lucene.directory`, `@DEV.roledb.directory`, `@DEV.roledb.jdbc.url`, `@DEV.import.*`) — tag resolution is applied per-resource, so the override file isn't limited to plain keys; it can carry tagged overrides of its own, independent of what's tagged in the base file.

## Activating tags: `CONSTRETTO_TAGS`

Tags come from the `CONSTRETTO_TAGS` system property or env var. `net.whydah.identity.config.ApplicationMode` reads env first, falling back to the system property:

```java
String tags = System.getenv(CONSTRETTO_TAGS);
if (tags == null || tags.isEmpty()) {
    tags = System.getProperty(CONSTRETTO_TAGS);
}
```

Set it on the real JVM with `-DCONSTRETTO_TAGS=DEV` (multiple tags comma-separated, e.g. `-DCONSTRETTO_TAGS=CI,NO_SECURITY_FILTER` — see the comment above the `@CI.` block). In tests there's no forked JVM to pass `-D` to, so tests call `ApplicationMode.setTags(...)` / `ApplicationMode.setCIMode()` to set the same system property programmatically (e.g. `UserAdminTest.java:57`, `IamDataImporterTest.java:43`), and `ApplicationMode.clearTags()` in teardown to undo it (`SecurityFilterTest.java:61`, `SecurityFilter2Test.java:66`). If you forget the teardown call, the tag leaks as a JVM-wide system property into whichever test runs next in the same JVM/fork.

## `NO_SECURITY_FILTER` isn't a properties-file tag

It never appears as an `@NO_SECURITY_FILTER.key=` line anywhere in the repo. `ApplicationMode.skipSecurityFilter()` reads the *same* `CONSTRETTO_TAGS` string and does a plain `tags.contains(NO_SECURITY_FILTER)` substring check — this isn't Constretto's tag-resolution mechanism at all, just a second, independent reader of the same env var/system property. It's consulted directly by `SecurityFilter` (`src/main/java/net/whydah/identity/security/SecurityFilter.java:105` and `:223`) to skip app/user-token validation entirely. Being a substring check, any `CONSTRETTO_TAGS` value that merely contains that text works — it doesn't have to be an exact, comma-delimited tag.

## DEFCON: declared in config, but not read from config

`src/main/resources/useridentitybackend.properties:1` sets `DEFCON=DEFCON5` — note the value is the literal string `DEFCON5`, not `5`; the README's install walkthrough shows `DEFCON=5` instead (README.md:62), a different literal. Despite the key existing in UIB's own properties file, nothing in UIB's code calls `config.evaluateToString("DEFCON")` (or any evaluate* variant) to read it back. The only three places `DEFCON` appears in UIB's source — `HealthResource.java:74`, `:102`, `:119`, and `ApplicationAuthenticationEndpoint.java:106` — all pull it live from `SecurityTokenServiceClient.getSecurityTokenServiceClient().getWAS().getDefcon()`, i.e. from STS's `WhydahApplicationSession` fetched over the wire at request time, not from UIB's own Constretto config. The `DEFCON` property in UIB's properties files is vestigial as far as UIB itself is concerned: changing it locally will not change what UIB's `/health` endpoint or threat-signal payload report — that value always comes from STS.

## Not duplicated here

This skill stays on the tag/override mechanics. It doesn't re-explain the data-import pipeline that `@DEV.import.*` / `@CI.import.*` feed into (`IamDataImporter` and friends) — see `whydah-uib-development` for that, and the sibling `whydah-uib-seed-data-bootstrap-formats` skill for the seed-file formats themselves.
