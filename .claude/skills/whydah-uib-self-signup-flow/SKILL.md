---
name: whydah-uib-self-signup-flow
description: Covers UserSignupEndpoint and UserSignupService, the unauthenticated self-registration path at POST /{applicationTokenId}/signup/user, and how it differs from admin-created users via UserResource (no userTokenId check, caller-supplied roleList is trusted as-is, and failures are swallowed into a 200 OK). Use this when touching self-signup, debugging "signup returns 200 but no user was created", or deciding what role a signed-up user should get.
---

# Whydah UIB self-signup flow

## Entry point

`POST /{applicationTokenId}/signup/user` → `UserSignupEndpoint.signupUser()`
(`src/main/java/net/whydah/identity/user/signup/UserSignupEndpoint.java`)

- Body is a `UserAggregate` JSON (parsed with `UserAggregateMapper.fromJson`), e.g.
  `{"username":"helloMe","firstName":"hello","lastName":"me","personRef":"","email":"hello.me@example.com","cellPhone":"+47 90221133"}`.
  `username` is required by convention (doc comment on the endpoint); `email` is enforced in code (see Validation below).
- Unlike admin user creation, the signup JSON can carry a `roleList` (inherited from `UserAggregate extends UserIdentity`, plain bean property `roleList` — see `Whydah-TypeLib`'s `UserAggregate.java`). Whatever roles are in that list get created for the new user in the same call.
- Delegates everything to `UserSignupService.createUserWithRoles(UserAggregate)`.

## Why this path skips admin auth

`SecurityFilter` (`src/main/java/net/whydah/identity/security/SecurityFilter.java`) lists
`userSignupPattern = "/signup/user"` in `patternsWithoutUserTokenId`. That means a request to
`/signup/user` only needs a valid UAS application-credential header (`uas-app-credentials[/xml]`)
to get past the filter — it is **never** checked against a `userTokenId`/STS session the way
`/{applicationtokenid}/{userTokenId}/user` (`UserResource.addUserIdentity`, the admin path) is.
Self-signup is "any caller holding an app credential can call this", not "an authenticated admin
is creating a user".

## How role assignment differs from admin-created users

Admin creation (`UserResource.addUserIdentity`, same file package `user/resource`) takes a plain
`UserIdentity` — it has **no** `roleList` field, so admins must create the user first and then call
the separate `/role/` endpoint (`UserResource.addRole` → `UserAggregateService.addUserApplicationRoleEntry`)
once per role, each one audited individually via `AuditLogDao`.

Self-signup instead takes the full `UserAggregate` (which does carry `roleList`) and, inside
`UserSignupService.createUserWithRoles`, immediately calls
`userAggregateService.addUserApplicationRoleEntries(uid, userAggregate.getRoleList())` in the same
request — no separate audit-per-role call, no check that the requested `applicationId`/`roleName`
is one a self-signed-up user should actually get. **There is no server-side default role** — the
code does not inject anything like a "basic user" role if `roleList` is empty or missing. The
existing test fixture (`UserSignupServiceTest`, same package) shows the shape callers are expected
to send for a conventional default:

```java
defaultRole.setOrgName("whydah");
defaultRole.setApplicationName("default");
defaultRole.setRoleName("whydah-user");
defaultRole.setRoleValue("enabled");
```

But that's just a convention baked into the test fixture, not enforced anywhere in
`UserSignupService` or `UserAggregateService` — whatever `roleList` the caller sends is what gets
persisted, since `addUserApplicationRoleEntries` loops the given list and calls `addRole` per entry
with no allow-list of roles/applications.

## Validation that applies (and what doesn't)

Both signup and admin creation funnel into the same
`UserIdentityServiceV2.addUserIdentityWithGeneratedPassword(UserIdentityWithAutomaticPasswordGeneration)`
(`src/main/java/net/whydah/identity/user/identity/UserIdentityServiceV2.java`), so these checks apply
to signup too:
- `username` must be non-null (`IllegalStateException` otherwise).
- `email` must be non-null/non-empty and pass `InternetAddress.validate()` (`IllegalArgumentException` on bad format).
- Duplicate username is rejected (`IllegalStateException`) unless the Lucene index disagrees with the
  DB (`!searcher.usernameExists(username) && userIdentityRepository.usernameExist(username)`), in which
  case the stale DB row is silently deleted and creation proceeds — a pre-existing inconsistency-repair
  path, not signup-specific.
- The password is **always** server-generated (`PasswordGenerator` via
  `UserIdentityWithAutomaticPasswordGeneration`) — signup cannot set its own password, same as admin
  creation. A caller-supplied `password` field in the signup JSON is ignored.

What does **not** apply to signup: none of the admin-side authorization/role-scoping checks, because
there are none to begin with — admin creation doesn't accept roles in the creation call, so the
question of "which roles can this admin grant" doesn't even arise there the way it does for signup.

## Gotcha: signup failures are invisible to the caller

`UserSignupEndpoint.signupUser` always responds `200 OK`. `UserSignupService.createUserWithRoles`:

```java
public UserAggregate createUserWithRoles(UserAggregate userAggregate) {
    UserAggregate returnUserAggregate;
    if (userAggregate != null) {
        ...
        try {
            rdbmsUserIdentity = userIdentityServiceV2.addUserIdentityWithGeneratedPassword(userIdentityExtension);
        } catch (Exception ex) {
            log.error("createUserWithRoles DB failed!", ex);
        }
        if (rdbmsUserIdentity != null && rdbmsUserIdentity.getUid() != null) {
            ...
            returnUserAggregate = ...;
        }
    }
    return userAggregate;   // <-- always the ORIGINAL input, not returnUserAggregate
}
```

`returnUserAggregate` is only ever computed, never returned — the method unconditionally returns the
*original input* `userAggregate`. So when creation fails (bad email, duplicate username, DB error —
anything thrown by `addUserIdentityWithGeneratedPassword`), the exception is swallowed, logged at
`error`, and the endpoint still echoes the caller's own submitted JSON back with `200 OK` and no `uid`
difference to detect failure by inspection. Contrast with the admin path
(`UserResource.addUserIdentity`), which explicitly maps `IllegalStateException` → `409 CONFLICT` and
other `RuntimeException`s → `400 BAD_REQUEST`.

Practical implication: if you're debugging "user signed up but can't log in" or "signup looked
successful but the user doesn't exist", check the UIB logs for `"createUserWithRoles DB failed!"`
rather than trusting the HTTP response — the response tells you nothing.

## Test coverage gap

`UserSignupServiceTest` (`src/test/java/net/whydah/identity/user/signup/UserSignupServiceTest.java`)
only exercises JSON (de)serialization of a `UserAggregate` with a role attached — it never calls
`createUserWithRoles` and has no DAO mocks. There is no existing test that exercises the DB-failure
path, the duplicate-username path, or the "does whatever roleList I sent actually get persisted"
path described above; a change here should add one rather than relying on this file for regression
safety.
