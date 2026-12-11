---
name: whydah-uib-knowledge-yaml-maintenance
description: Explains this repo's KCP manifest (knowledge.yaml), its 7 units, and the ed25519 auto-signing GitHub Action that fires on push to knowledge.yaml on main/master. Use when editing knowledge.yaml, when a unit's path/version/triggers look out of date, when knowledge.yaml.sig needs to be understood or regenerated, or when checking whether the manifest's `version`/`updated` fields still match pom.xml (they currently drift: manifest says 2.30.6-SNAPSHOT/2026-06-20, pom.xml is 2.30.16-SNAPSHOT).
---

# Whydah-UserIdentityBackend KCP manifest maintenance

This repo publishes its own KCP (Knowledge Context Protocol) manifest at the repo
root: `knowledge.yaml`, signed as `knowledge.yaml.sig`. This skill is about
keeping *that manifest itself* correct and re-signed — not about the Java code
it describes (see `whydah-uib-development`, `whydah-core-backend`,
`whydah-sdk-development`, `whydah-sts-development`, `cantara-whydah` for the
code-domain skills).

## What's in knowledge.yaml

- `kcp_version: "0.26"`, `project: whydah-user-identity-backend`
- `version:` and `updated:` — meant to track the Maven release line, but **not
  wired to pom.xml automatically**. Nothing updates these on a `mvn release`.
- 7 `units`, each a `{id, path, intent, scope, audience, validated, triggers}`,
  plus `depends_on` where relevant:
  1. `user-store` → `src/main/java/net/whydah/identity/user/identity` (scope: global)
  2. `application-store` → `src/main/java/net/whydah/identity/application` (scope: module)
  3. `role-management` → `src/main/java/net/whydah/identity/user/role` (scope: module, depends_on user-store)
  4. `user-search` → `src/main/java/net/whydah/identity/user/search` (scope: module, depends_on user-store)
  5. `user-resource` → `src/main/java/net/whydah/identity/user/resource` (scope: global, depends_on user-store/role-management/user-search)
  6. `health` → `src/main/java/net/whydah/identity/health` (scope: module)
  7. `security` → `src/main/java/net/whydah/identity/security` (scope: module)
- A `relationships` block restating the `depends_on` edges as `{from, to, type: depends_on}` triples — keep both in sync if you add/remove a dependency.
- A `serving` block (KCP SPEC v0.26 §3.12) pointing at the raw GitHub URL for
  this same `knowledge.yaml` and at `https://mcp.cantara.no/mcp` as the
  authorized MCP representative.

## The signing action

`.github/workflows/sign-kcp.yml`:

```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
jobs:
  sign:
    uses: Cantara/.github/.github/workflows/sign-kcp.yml@main
    secrets: inherit
```

- Triggers **only** on a push that touches `knowledge.yaml`, on `main` or
  `master`. Editing units/paths/version in a PR does nothing by itself — the
  signature only gets refreshed once the change lands on the default branch.
- The actual signing logic lives in the org-wide reusable workflow
  `Cantara/.github/.github/workflows/sign-kcp.yml@main` (not in this repo) —
  `secrets: inherit` hands it whatever org/repo secret holds the ed25519
  private key. This repo only holds the public half: `knowledge.yaml`'s
  `signing.public_key` (`MCowBQYDK2VwAyEAuipgusnqU9vjf3p2yPVLD/DmERT6tBbLOqEETdxAhMU=`).
- `signing.scope: this-manifest` — the signature in `knowledge.yaml.sig`
  covers the manifest file itself, not the described source tree.
- Practical effect: if you hand-edit `knowledge.yaml.sig` or forget to push to
  `main`/`master`, the signature silently goes stale relative to the manifest
  content. There's no CI check in *this* repo that fails a PR for a stale
  signature — staleness is only caught by whoever verifies the signature
  downstream (e.g. an MCP consumer checking `knowledge.yaml` against
  `knowledge.yaml.sig` with the published public key).

## Known drift (found 2026-12-11, not yet fixed)

`knowledge.yaml` has `version: 2.30.6-SNAPSHOT` / `updated: "2026-06-20"`, but
`pom.xml` is actually at `2.30.16-SNAPSHOT` (`<version>` on line 5 of
`pom.xml`, under `<groupId>net.whydah.identity</groupId>`). Ten patch releases
have happened since the manifest was last touched, and nothing enforces
keeping them aligned.

When you notice this kind of drift:
1. Update `version:` and `updated:` in `knowledge.yaml` to match the real
   `pom.xml` version and today's date.
2. Re-check the 7 units' `path:` values still exist and `validated:` dates are
   still defensible for what changed since — bump `validated:` on any unit
   whose described behavior actually changed, leave untouched units alone.
3. Commit straight to `master` (or merge a PR into it) — the signing workflow
   only fires on that push, there is no manual re-sign step to run locally.
4. Don't hand-edit `knowledge.yaml.sig` — it is a workflow output, not source;
   if it's wrong, the fix is pushing a corrected `knowledge.yaml`, not editing
   the `.sig` file.

There is no cron or scheduled check in this repo that catches this drift on
its own — it's only ever noticed by someone reading `knowledge.yaml` next to
`pom.xml`, which is exactly the check this skill exists to prompt.
