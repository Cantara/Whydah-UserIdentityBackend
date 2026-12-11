---
name: whydah-uib-rest-endpoint-duplication-traps
description: Catalogs near-duplicate REST endpoints in Whydah-UserIdentityBackend's resource layer (PasswordResource vs PasswordResource2, and the three ApplicationsResource "find" endpoints) that look redundant but differ in auth, masking, or key type. Use when fixing a bug, changing auth/validation, or adding a field in PasswordResource(2) or ApplicationsResource — a fix applied to one twin and not its near-duplicate is a real, repeatable failure mode here.
---

# UIB REST endpoint duplication traps

This resource layer has grown twin/triplet endpoints that do *almost* the same
thing through different paths. They are not dead code — `SecurityFilter` has a
matching regex for each shape, so all of them are still routed and reachable.
Before touching password-reset or application-search logic, check whether the
other twin needs the same change.

## 1. `PasswordResource` vs `PasswordResource2` — not interchangeable

Both live in `src/main/java/net/whydah/identity/user/resource/`. They are
**not** old-vs-dead-code; both are wired into `SecurityFilter` and both have
passing endpoint tests.

| | `PasswordResource` | `PasswordResource2` |
|---|---|---|
| `@Path` | `/password/{applicationtokenid}` | `/{applicationtokenid}` |
| User key | **username** in the path | **uid** in the path |
| Reset endpoint | `@Deprecated` `GET`/`POST /reset/username/{username}` | current `POST /user/{uid}/reset_password` |
| Change endpoint | `@Deprecated` `POST /reset/username/{username}/newpassword/{token}`, plus non-deprecated `POST /change/{adminUserTokenId}/user/username/{username}` | `POST /user/{uid}/change_password` (query param `changePasswordToken`) |
| JSON parsing | `org.json.JSONObject` | Jayway `JsonPath` |
| Password strength check | only in `setPassword` (blacklist only) | blacklist **and** `MIN_PW_LENGTH = 8` in `authenticateAndChangePasswordUsingToken` |

Matched by `SecurityFilter` via two *different* regexes that both live in
`patternsWithoutUserTokenId`:
- `pwPattern2 = "(.*)/reset/username/(.*)"` → matches `PasswordResource`'s
  username-keyed deprecated paths.
- `pwPattern = "/user/.+/(reset|change)_password"` → matches
  `PasswordResource2`'s uid-keyed current paths.

**The trap:** `PasswordResource.setPassword()` grants the `PW_SET` role by
reading constants (`PW_APPLICATION_ID`, `PW_APPLICATION_NAME`, `PW_ORG_NAME`,
`PW_ROLE_NAME`, `PW_ROLE_VALUE`) **off `PasswordResource2`** — it has no
constants of its own for this. The two classes are coupled on purpose. If you
change the role-grant shape in `PasswordResource2`, the deprecated flow in
`PasswordResource` silently inherits it (or silently breaks if the constant
names change). Conversely, a password-strength or validation fix added to
`PasswordResource2.authenticateAndChangePasswordUsingToken` (e.g. the
`MIN_PW_LENGTH` check) has **no equivalent** in `PasswordResource.setPassword`
— only the blacklist check is duplicated there, length is not. If you're
asked to "tighten password validation," check both files or you fix one path
and leave the deprecated-but-still-live other path weaker.

Tests: `PasswordResourceEndpointTest` (hits `/password/{applicationtokenid}/reset/username/{username}` paths) and `PasswordResource2EndpointTest` (hits `/{applicationtokenid}/user/{uid}/reset_password` and `.../change_password`) are separate test classes — passing one tells you nothing about the other.

## 2. `ApplicationsResource` — three "find" endpoints, one undertested, one unmasked

All three live in `src/main/java/net/whydah/identity/application/ApplicationsResource.java`, same class:

```java
@GET @Path("/applications/find/{q}")
public Response findUsersNoUserToken(...)        // no userTokenId required

@GET @Path("/find/applications/{q}")
public Response findUsersNoUserToken2(...)        // no userTokenId required, identical body

@GET @Path("/{userTokenId}/applications/find/{q}")
public Response findUsers(...)                    // userTokenId required
```

Notice the misleading names: `findUsersNoUserToken` / `findUsersNoUserToken2`
search **applications**, not users (the method names are a copy-paste
leftover from a user-search method elsewhere). All three call
`applicationService.search(query)`.

**The trap that actually matters — masking differs by path, not by intent:**
- `findUsersNoUserToken` and `findUsersNoUserToken2` both serialize with
  `ApplicationMapper.toSafeJson(applications)`, which masks the application
  secret (`security.setSecret("*************")`) and strips
  `allowedIpAddresses` (see `ApplicationMapper.toSafeJson` in
  Whydah-TypeLib).
- `findUsers` (the userTokenId-gated one) serializes with
  `ApplicationMapper.toJson(applications)` — **no masking**, the real
  application secret goes out in the response.

So the "more open" paths (`/applications/find/{q}`, `/find/applications/{q}`,
reachable via `SecurityFilter`'s `patternsWithoutUserTokenId` list with no
user-token check) happen to be the masked ones, and the path that requires a
valid user token (`/{userTokenId}/applications/find/{q}`) is the one that
leaks the secret. That's *probably* intentional (an authenticated caller is
trusted with the secret) but it means: if you ever add a fourth variant, or
change which path requires a token, you must also check which `toJson`
variant it calls — the masking and the auth gate are two independent axes
that happen to correlate today, not one derived from the other.

`SecurityFilter` has regexes for both no-token paths:
```java
applicationSearchPatten_  = "/applications/find/(.*?)";   // findUsersNoUserToken
applicationSearchPatten2_ = "/find/applications/(.*?)";   // findUsersNoUserToken2
```
Both are in `patternsWithoutUserTokenId`, confirming both are live, intentionally-open routes — not legacy cruft one of them.

**Test coverage gap:** `ApplicationsResourceTest` does not call any of
`findUsersNoUserToken`, `findUsersNoUserToken2`, or `findUsers` by path or
name — grep for `find` in that test class and you'll only find the create
endpoint being tested. All three "find" methods are currently exercised by
nothing in `src/test/java`. If you fix a bug in one of them, there is no test
that will catch you forgetting the other two, and no test that proves your
fix didn't just get made to the wrong twin.

## Working rule

Before changing resource-layer behavior in these two classes, grep the
*other* file/method with the same purpose first:
```bash
grep -n "PW_APPLICATION_ID\|PW_ROLE_NAME\|MIN_PW_LENGTH" src/main/java/net/whydah/identity/user/resource/PasswordResource*.java
grep -n "toSafeJson\|toJson\|@Path" src/main/java/net/whydah/identity/application/ApplicationsResource.java
```
and check `SecurityFilter.patternsWithoutUserTokenId` to see whether the path
you're changing is one of several regexes guarding equivalent-looking routes.
