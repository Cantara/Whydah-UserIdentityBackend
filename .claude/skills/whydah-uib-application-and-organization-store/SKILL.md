---
name: whydah-uib-application-and-organization-store
description: Covers the Application domain in Whydah-UserIdentityBackend (ApplicationDao, ApplicationCredentialRepository, ApplicationService, ApplicationAuthenticationEndpoint, the Lucene application index) and the separate, much thinner Organization store (OrganizationDao/OrganizationRepository), as a CRUD and authentication surface distinct from user identity. Use this when touching application CRUD/search endpoints, application-to-application authentication (`/application/auth`), the application Lucene index, `ApplicationCredentialRepository`'s cached app credentials, or anything under `net.whydah.identity.organization`.
---

# UIB Application & Organization Store

Two persistence surfaces in `net.whydah.identity` that are easy to confuse with the user-identity
store because they share the same patterns (JDBC `BasicDataSource` + `JdbcTemplate` Dao, a thin
Repository/Service wrapper, a Lucene index) but are a completely separate domain: applications
(API clients of Whydah, not end users) and organizations (a flat appId→name lookup table, not
part of the `Application` JSON blob).

## Application storage: one JSON blob per row, not columns

`ApplicationDao` (`src/main/java/net/whydah/identity/application/ApplicationDao.java`) stores the
whole `net.whydah.sso.application.types.Application` object as a single serialized JSON string:

```sql
-- V1_1_0__appModelJson.sql
CREATE TABLE Application (
  id varchar(64) PRIMARY KEY,
  json LONGVARCHAR
);
```

`SELECT id, json from Application` (package-private `APPLICATIONS_SQL`/`APPLICATION_SQL`, overridden
with a `GROUP BY`/`ORDER BY` variant when `dataSource.getDriverClassName()` contains `"mysql"` — the
same per-dialect-string-swap pattern used elsewhere in this repo, not a Flyway-per-dialect split for
this particular query). Rows are mapped back by the inner `ApplicationMapper2` `RowMapper`, which has
a **silent fallback**: if `ApplicationMapper.fromJson(json)` throws, it retries once after doing
`json.replace("0000", "0")` and logs a warning — a workaround for some historically malformed stored
JSON, not a general parser. If you ever see `Application2 - Unable to parse json` in logs, that's
this path firing, and the stored JSON for that app is probably still subtly wrong even after the
patch succeeds.

Note this table is named `Application` (singular) and is distinct from the old `Applications`
(plural, column-per-field) table created by `V1_0_0__ddl.sql` — that older table is dead schema,
not read by current code; don't resurrect queries against it.

`ApplicationDao.create()` does a `getApplication(id)` existence check before inserting and returns
`false` (not an exception) if the id is already taken — callers must check the boolean, there's no
other signal.

## ApplicationService: CRUD + the dual Lucene-vs-DB truth problem

`ApplicationService` (`.../application/ApplicationService.java`) wraps `ApplicationDao` plus a
`LuceneApplicationIndexer`/`LuceneApplicationSearch` pair (own index, separate from the user Lucene
index — see `net.whydah.identity.application.search`). Every mutating DAO call is paired with an
index call: `create()` → `addToIndex`, `update()` → `updateIndex`, `delete()` → `removeFromIndex`.
If you add a new mutation path that calls `applicationDao` directly, you *will* desync the index —
this has apparently already happened once, because `getApplications()` contains defensive recovery
logic:

```java
if (getApplicationIndexSize() != applicationDBList.size()) {
    log.warn("App DB count and lucence size mismatched ...");
    importApplicationsIfEmpty(applicationDBList);
}
```

...except `importApplicationsIfEmpty()` only actually re-imports `if
(luceneApplicationSearch.getApplicationIndexSize()==0)` — so a *partial* mismatch (index has some
but not all apps) is logged every call but never self-heals. `search()` has the same shape: it
queries Lucene first and only falls back to the DB (via `importApplicationsIfEmpty`) when Lucene
returns zero/empty or throws. The re-import itself runs on a bare `new Thread(...)` guarded by a
`ReentrantLock.tryLock()` (not `lock()`) — a concurrent caller during import just skips the import
silently rather than waiting, so don't rely on "call search() once and the index will be warm by the
time you call it again."

`getApplicationIndexSize()` is called twice per `getApplications()` invocation (once in the mismatch
check, once logged) — each call reopens the Lucene reader, so this is a real double cost if apps are
numerous, not just a style nit.

## Application auth is a separate thing from user auth

`ApplicationService.authenticate(ApplicationCredential)` (bottom of the same class) checks an
`ApplicationCredential` against the stored `Application.getSecurity().getSecret()` — plain string
equality after `.trim()` on both sides, no hashing (unlike user passwords, which go through
`BCryptService`). This is intentionally a different, weaker model: applications are trusted system
clients configured by ops, not end users.

`ApplicationAuthenticationEndpoint` (`@Path("/{applicationtokenId}/application/auth")`) is the HTTP
surface for it. It requires **two** app credentials in the same POST, both form-encoded XML
(`ApplicationCredentialMapper.fromXml`), not JSON:
- `uasAppCredentialXml` — must authenticate as a *known* application (in practice: UAS)
- `appCredentialXml` — the application actually being authenticated

Both must pass `ApplicationService.authenticate()` or the endpoint returns 403; any exception
anywhere in the method (bad XML, missing param, null credential) is swallowed by a bare
`catch (Exception e) {}` that falls through to the same 403 — so a malformed request and a correct
credential mismatch are indistinguishable from the response alone. **Gotcha confirmed against the
test suite**: `ApplicationAuthenticationEndpointTest.testApplicationAuthOK()` only sends the
`uasAppCredentialXml` form param and omits `appCredentialXml` entirely — and asserts `statusCode(403)`,
i.e. even the test named "OK" expects a 403 today, because without `appCredentialXml` the method
throws before reaching the success path. There is currently no test in this file that exercises the
real success (204) response — if you're asked to verify app-to-app auth actually succeeds, write
that test first, don't trust this file's existing coverage.

`notifyFailedAttempt()` on this endpoint reports intrusions via `CommandSendThreatSignal` to STS and
`HealthCheckService.addIntrusion()`, but nothing in `authenticateApplication()` currently calls it —
the wiring exists but isn't invoked on the 403 paths.

## ApplicationCredentialRepository: a permanent, unrefreshed cache

`ApplicationCredentialRepository` (`.../application/ApplicationCredentialRepository.java`) hands out
`ApplicationCredential` for exactly three well-known applications, resolved from config properties
and cached **forever** in instance fields once first read:

```java
public ApplicationCredential getUibAppCred() {
    if (uibAppCred == null) {
        uibAppCred = getAppCredentialForApplicationId(uibAppId);
    }
    return uibAppCred;
}
```
(same pattern for `getUasAppCred()` / `getStsAppCred()`.) The three ids come from
`@Value` properties `my_applicationid`, `uas_applicationid`, `securitytokenservice_applicationid`
(`useridentitybackend.properties`). In the shipped dev config, `my_applicationid` (UIB itself) and
`securitytokenservice_applicationid` (STS) are **both `2210`** — if you're chasing a bug where "UIB
cred" and "STS cred" look identical in a dev environment, this is why, not a code defect.

Because the lookup is cache-once, **rotating an application's secret in the `Application` table does
not take effect for `AuthenticationService.isAuthenticatedAsUAS()`** (the one consumer, in
`net.whydah.identity.security.AuthenticationService`) until the process restarts. There's no
invalidation hook tied to `ApplicationService.update()`/Lucene re-index — if you add one, this is the
class that needs it.

## The Lucene application index fields

`LuceneApplicationIndexerImpl` (`application/search/`) indexes four fields per `Application`:
`applicationid` (untokenized, exact match), `applicationname` (untokenized), `fulljson`
(tokenized, `ApplicationMapper.toJson`), `fullsearch` (tokenized, `ApplicationMapper.toPrettyJson`
— a *different* serialization than `fulljson`, used only to widen match surface). `search()` in
`LuceneApplicationSearchImpl` boosts `applicationid` 2.5x and `fulljson` 2x over `fullsearch` (1x) in
a `MultiFieldQueryParser`, and `buildWildCardQuery()` strips underscores from the query string before
turning each token into `term^2 term*` — so a query containing `_` will not match stored values that
contain `_` verbatim (e.g. searching `my_app` effectively searches `myapp`/`myapp*`). This is a
different analyzer/boost setup than the user Lucene index (`LuceneUserIndexer`/`LuceneUserSearch`);
don't assume the two indexes behave the same way or share boost weights.

`isApplicationExists(id)` and `searchApplicationName(query)` exist on `LuceneApplicationSearchImpl`
but have no caller anywhere in `src/main/java` as of this writing — dead-but-present public API, not
necessarily safe to delete without checking external SDK/test usage first.

## Organization store: deliberately thin, no REST surface at all

`net.whydah.identity.organization` (`OrganizationDao`, `OrganizationRepository`,
`OrganizationRowMapper`) is a much smaller analog of the Application store, and it is **not wired to
any JAX-RS resource** — grep `src/main/java` for `OrganizationRepository`/`OrganizationDao` and the
only callers are `OrganizationImporter` (bulk CSV import) and the organization classes themselves.
There is no `OrganizationResource`; if a ticket asks for an organization CRUD HTTP endpoint, one does
not exist yet in UIB and would need to be added from scratch (model `ApplicationResource` if so).

Schema (`V1_0_0__ddl.sql`):
```sql
CREATE TABLE Organization (
  ID varchar(32),
  Name varchar(255)
);
```
No primary key, no uniqueness constraint — by design, one `id` (really an *application* id, confusingly
named `appId` on the `Organization` model, `net.whydah.identity.dataimport.Organization`) can have many
rows, one per organization name under that application. Dedup is done in application code, not the
schema: `OrganizationRepository.addOrganization()` calls a private `filterOrganizationFromList(appId,
name)` that pulls *all* rows for that `appId` and does a case-insensitive name match in a stream
before inserting — `Organization.equals()`/`hashCode()` only compare `appId` (name is ignored), so
don't rely on `List.contains()`/`Set` semantics for these objects; always go through
`filterOrganizationFromList`-style appId+name matching instead.

Import format (`OrganizationImporter.parseOrganizations`, e.g.
`src/main/resources/prodInitData/organizations.csv`): two-column CSV, `#`-prefixed comment lines
skipped, no header requirement beyond that:
```
#applicationId, organizationName
100, Operations
100, Support
```
`validateLine` only checks `lineArray.length >= 2` — extra trailing columns are silently ignored, not
rejected.

## Quick orientation: which class owns what

| Concern | Class |
|---|---|
| Application JSON persistence | `application.ApplicationDao` |
| Application CRUD + Lucene sync + app-to-app auth check | `application.ApplicationService` |
| Cached well-known app credentials (UIB/UAS/STS) | `application.ApplicationCredentialRepository` |
| HTTP CRUD for one application | `application.ApplicationResource` (`/{applicationtokenid}/{userTokenId}/application`) |
| HTTP list/search for applications | `application.ApplicationsResource` (`/applications`, `/applications/find/{q}`, `/find/applications/{q}`) |
| App-to-app authentication endpoint | `application.ApplicationAuthenticationEndpoint` (`/{applicationtokenId}/application/auth`) |
| Application Lucene index | `application.search.LuceneApplicationIndexer(Impl)` / `LuceneApplicationSearch(Impl)` |
| Organization persistence (CSV-import only, no REST) | `organization.OrganizationDao` / `OrganizationRepository` |
