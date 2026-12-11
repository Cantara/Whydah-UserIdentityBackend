---
name: whydah-uib-ops-deployment-scripts
description: Explains the scripts/ directory in Whydah-UserIdentityBackend — which of start-service.sh, create-service.sh, download_and_restart_if_new.sh, semantic_update_service.sh and reportServiceHealthToVisuale.sh are the live Cantara ops convention (wired into scripts/CRON) versus the dead/superseded scripts/legacy/ scripts, plus a real bug (a missing scripts/kill-service.sh) and other gotchas found by reading the files. Use this when touching, running, or adapting any script in scripts/ or scripts/legacy/, writing a deploy/cron job for a UIB node, or deciding whether a legacy script can be deleted or revived.
---

# Whydah-UserIdentityBackend ops/deployment scripts

`scripts/` is a grab-bag of real production ops tooling for running a UIB node on an
EC2-style box, built up over time. Not everything in it is current, and one of the
"current" scripts has a broken reference. This skill is the map.

## What's actually live: `scripts/CRON`

`scripts/CRON` is the ground truth for what runs in production:

```
*/13 * * * * ./scripts/download_and_restart_if_new.sh
* * * * *  ./scripts/reportServiceHealthToVisuale.sh > /dev/null
```

Everything reachable from these two entries is current. Everything else in
`scripts/` (outside `legacy/`) is a one-off/manual helper. Everything inside
`scripts/legacy/` is dead.

## The live chain

1. **`scripts/download_and_restart_if_new.sh`** (cron, every 13 min) calls, in order:
   - `./scripts/semantic_update_service.sh`
   - on success (exit 0): `./scripts/kill-service.sh` then `./scripts/start-service.sh`
   - on failure: checks `ps -ef | grep java | grep UserIdentityBackend.jar` and only
     calls `./scripts/start-service.sh` if no process is found (self-healing restart).

   **Bug / gotcha**: `./scripts/kill-service.sh` is referenced but **does not exist**
   anywhere in this repo, in `scripts/` or `scripts/legacy/`, and `git log --follow`
   on that path returns nothing — it was never committed. The success branch of
   `download_and_restart_if_new.sh` will fail at that line (`sh` just prints "No such
   file or directory" and continues to the next line, since this isn't `set -e`). In
   practice the box this ran on must have had a hand-maintained `kill-service.sh`
   that never made it into version control. If you're re-provisioning a UIB node from
   this script as-is, you need to write a `kill-service.sh` yourself (e.g. `pkill -f
   UserIdentityBackend.jar`) before cron will actually restart the service — don't
   assume the committed scripts are a complete, runnable deploy pipeline.

2. **`scripts/semantic_update_service.sh`** does the real work: downloads the matching
   jar from a Maven repo (Nexus-style `maven-metadata.xml`), based on config sourced
   from **`scripts/semantic_update_service.properties`**:
   ```
   VERSION_PATTERN=SNAPSHOT
   RELEASE_REPO=https://mvnrepo.cantara.no/content/repositories/releases
   SNAPSHOT_REPO=https://mvnrepo.cantara.no/content/repositories/snapshots
   GROUP_ID=net/whydah/identity
   ARTIFACT_ID=UserIdentityBackend
   ```
   It supports version-pattern wildcards (`1.2.*`, `*`, `SNAPSHOT`, exact versions),
   an optional publish delay (`--delay=24h`/`90m`), SHA1-based skip-if-unchanged, and
   keeps the 4 newest jars plus the active symlink (`ls ... | tail -n +6 | xargs rm`
   around line 161–164). Exit code **0 means a new jar was downloaded and the
   `${ARTIFACT_ID}.jar` symlink was updated**; exit code 1 means no update (or error)
   — that's the exact contract `download_and_restart_if_new.sh` branches on, so don't
   "fix" this script to always exit 0.

   Despite the header comment inside the file calling itself
   `update-service-template.sh` (it's a generic template, same origin as the
   `create-service.sh`-generated `update-service.sh` — see below), the file actually
   committed here is `semantic_update_service.sh`, paired 1:1 with
   `semantic_update_service.properties`. Don't go looking for a separate
   `update-service-template.sh` in this repo; there isn't one.

3. **`scripts/start-service.sh`** — the real current start script:
   ```
   /usr/bin/java  -DIAM_MODE=DEV -DCONSTRETTO_TAGS=DEV -Dlogback.configurationFile=/home/UserIdentityBackend/logback.xml -jar /home/UserIdentityBackend/UserIdentityBackend.jar
   ```
   **Gotcha**: this hardcodes `-DIAM_MODE=DEV -DCONSTRETTO_TAGS=DEV` and runs in the
   foreground (no `nohup`/`&`), with absolute paths baked in for user
   `UserIdentityBackend` (home `/home/UserIdentityBackend`). If you're cloning this
   for a QA/prod box, you must edit the Constretto tag and `IAM_MODE` here — it is
   not environment-driven. Compare against `service.port=9995` in
   `src/main/resources/useridentitybackend.properties`, which is what
   `reportServiceHealthToVisuale.properties`' `healthUrl=http://localhost:9995/uib/health`
   depends on matching.

4. **`scripts/reportServiceHealthToVisuale.sh`** (cron, every minute) polls
   `$healthUrl` 10 times with a 4s sleep, PUTs the JSON health response (or a canned
   `scripts/Visuale_FAIL.json` on failure — note: that file is referenced but not
   present in this repo either) to two Visuale endpoints from
   **`scripts/reportServiceHealthToVisuale.properties`**. That properties file ships
   with placeholder domains (`visuale-qa.mydomain.no`, `visuale.mydomain.no`) and a
   placeholder node id (`node_7898783`) — it's a template to copy and fill in per
   node, not a working config as committed.

## Manual/provisioning helper (not cron-driven, still current-ish)

**`scripts/create-service.sh`** — run once by hand when provisioning a new box/user
for a service. Takes `<ServiceName> <com.group.id>`, creates a Linux user via `sudo
useradd -m`, writes a `su_to_<user>.sh` helper, a per-user `start-service.sh` (plain
`nohup java -jar`, unrelated to the repo's own `start-service.sh`), and downloads a
generic `update-service.sh` template from
`https://raw.githubusercontent.com/Cantara/devops/master/scripted_deploy/update-service-template.sh`
via `sed` substitution of `{artifact-id}`/`{group-id}`.

**Treat this file's content with suspicion**: as committed, it contains a corrupted
copy-paste — the whole script repeats itself starting at line 24 with a literal
captured shell prompt embedded mid-file (`[ec2-user@ip-10-30-1-158 ~]$ more
create-service.sh`), i.e. someone pasted `more create-service.sh` output from a
running box back into the committed file. Read past line 24 before trusting logic
near the top of the file — the second copy (lines 25–93) is the complete, correct
version; lines 1–23 are a truncated duplicate.

## `scripts/legacy/` — dead, do not wire into new automation

None of these are referenced by `scripts/CRON` or by any other committed script.

- **`legacy/update-service.sh`** — the predecessor to `semantic_update_service.sh`.
  Hardcodes `A=UserIdentityBackend`, `V=SNAPSHOT`, uses plain `wget` against
  `http://mvnrepo.cantara.no/.../net/whydah/identity/UserIdentityBackend` (same
  group/artifact as the current properties file, confirming the lineage) with no
  version-pattern flexibility, no delay support, no SHA-based skip. Superseded
  outright — `semantic_update_service.sh` is a strict superset.
- **`legacy/legacy-start-service.sh`** — explicitly tagged in its own comment as used
  by `https://github.com/Cantara/Whydah/tree/master/dev-quickstart`, i.e. this is the
  **dev-quickstart** start script, not an ops-box one. It supports `Version=FROM_SOURCE`
  (finds a locally-built SNAPSHOT jar under `target/`) as an alternative to a fixed
  `UserIdentityBackend.jar`. If you're working on the dev-quickstart flow rather than
  a deployed node, this is the relevant script — but it still lives under `legacy/`,
  so don't assume dev-quickstart docs elsewhere have been updated to point at it.
- **`legacy/sync_upstream.sh`** — `git remote add upstream
  https://github.com/altran/Whydah-UserIdentityBackend.git` then merge+push. This is
  from when the repo tracked an `altran` fork. There is no `altran` remote in this
  checkout and no reason to expect one — this script is a historical artifact of a
  prior upstream relationship, not something to run against the current
  `Cantara/Whydah-UserIdentityBackend` origin.

## Quick decision rule

If you're asked to change deploy/restart/health-report behavior for a running UIB
node: edit `download_and_restart_if_new.sh`, `semantic_update_service.(sh|properties)`,
`start-service.sh`, or `reportServiceHealthToVisuale.(sh|properties)`, and update
`scripts/CRON` if the schedule or entrypoint changes. If you're asked to provision a
*new* box/user from scratch, `create-service.sh` is the (fragile, duplicated-content)
starting point — read past its line-24 artifact first. Never extend
`scripts/legacy/*` in place; if one of those needs new capability, that capability
almost certainly already exists in the non-legacy equivalent above it.
