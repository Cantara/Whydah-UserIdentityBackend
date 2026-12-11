# Whydah-UserIdentityBackend

## Purpose
The identity storage backend for Whydah. Stores user identities and their relationships to roles, applications, and organizations. Provides the persistence layer that SecurityTokenService and UserAdminService depend on for identity data.

## Tech Stack
- Language: Java (pom.xml pins `maven.compiler.release=21`; don't trust `.travis.yml`'s zulu-8 matrix)
- Framework: Jersey 2.x (`javax.ws.rs`), Jetty 9.x, Spring 5.x (DI)
- Build: Maven
- Key dependencies: Whydah-Admin-SDK, Lucene (search), Flyway (DB migrations), Jersey, Spring

## Architecture
Standalone microservice that manages the persistent storage of user identities. **Primary store is RDBMS (Flyway-migrated) + Lucene for search — not LDAP.** Exposes REST APIs for identity CRUD operations. Optionally requires SecurityTokenService for authorization of incoming requests. The foundational data store that underpins the entire Whydah identity system.

**Warning:** README.md's "Installation" section describes an embedded-LDAP setup (`ldap.embedded`, `ldap.primary.*`, etc.). None of those properties are read anywhere in the code — treat that section as stale/aspirational, not a setup guide (see `whydah-uib-readme-vs-actual-architecture`).

## Key Entry Points
- REST API for identity operations
- `/health` - Health check
- `start_service.sh` - Service startup
- Lucene-based user search index

## Development
```bash
# Build
mvn clean install

# Run
java -jar target/UserIdentityBackend-*.jar
```

## Domain Context
Whydah IAM identity persistence. The authoritative store for user identities, credentials, and access relationships. All authentication and user management operations ultimately read from or write to this backend.

## Skills
`.claude/skills/` has 13 topic-specific skills on UIB internals (build/CI reality, Flyway dialects, Constretto config, security-filter endpoint onboarding, self-signup, seed data, ops scripts, etc.) — also declared in `knowledge.yaml`. Load the one matching the task rather than relying on this file alone. For broader context, the depth lives in these (global) skills:
- `whydah-uib-development` — primary: domain model, patterns, gotchas for this codebase
- `cantara-whydah` and `whydah-core-backend` — cross-repo Whydah/Cantara context
- `whydah-sdk-development` / `whydah-sts-development` — integration boundaries (SDK, STS)

## Freshness caution
`/src/cantara/Whydah-UserIdentityBackend`'s local checkout can lag `origin/master` by months (verified ~3.5 months stale on 2026-12-11). `knowledge.yaml`'s `version`/`updated` fields can likewise lag `pom.xml` (manifest said `2.30.6-SNAPSHOT`/`2026-06-20` while `pom.xml` was already `2.30.16-SNAPSHOT`). Spot-check both against `origin` before treating either as current.
