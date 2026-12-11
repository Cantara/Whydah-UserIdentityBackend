---
name: whydah-uib-security-filter-endpoint-onboarding
description: Procedure for wiring a new REST endpoint in Whydah-UserIdentityBackend through SecurityFilter correctly, so it is neither silently rejected with 401/403 nor silently left reachable without real end-user verification. Use when adding a new JAX-RS resource/path, when a new endpoint returns an unexpected 401/403 despite looking like a working sibling, or when deciding whether a path belongs in SecurityFilter.patternsWithoutUserTokenId.
---

# Onboarding a new endpoint into SecurityFilter

`SecurityFilter` (`src/main/java/net/whydah/identity/security/SecurityFilter.java`)
decides auth requirements **purely from the URL shape**, not from any annotation on
your resource method. There is no `@RequiresUserToken` or similar — if your new
endpoint's path doesn't line up with what the filter expects, you get either a
silent 401 on every call, or a silent full bypass of per-user verification. This
skill is the procedure for getting that right the first time, plus how to verify it.

(`whydah-uib-development` documents today's open-path list as static facts, and
`whydah-uib-rest-endpoint-duplication-traps` catalogs the existing
`PasswordResource`/`PasswordResource2` and `ApplicationsResource` twins this filter
already guards. Read those for *what exists*; this skill is for *what to do when
you add one more*.)

## The two tiers, and where they actually live

1. **Tier 1 — app-level trust**, in `doFilter()` (lines 212-261). Requires the
   `uas-app-credentials` (or `uas-app-credentials/xml`) header to carry an
   `ApplicationCredential` that `authenticationService.isAuthenticatedAsUAS(...)`
   accepts (`requestViaUas`, lines 314-334). Fails closed with `403 FORBIDDEN`
   (line 258), except for `/health`.
2. **Tier 2 — end-user token**, in `authenticateAndAuthorizeRequest(pathInfo)`
   (lines 89-171), only reached once Tier 1 passed. Fails with `401 UNAUTHORIZED`.

Adding a new endpoint is really a Tier-2 decision: does it need a real,
STS-verified `UserToken`, or is app-level trust (Tier 1) enough?

## The exact string your pattern has to match

Before any regex runs, `pathInfo` is transformed twice — get this wrong and your
new regex will never match (or will match the wrong thing):

```java
String path = pathInfo.substring(1);                 // line 97: drop leading "/"
...
if (path.indexOf("/") > 0) {
    path = path.substring(path.indexOf("/"));         // lines 115-118: drop the FIRST
}                                                       // segment, assumed applicationTokenId
```

So for a resource with JAX-RS path `/{applicationtokenid}/signup/user`
(`UserSignupEndpoint`), the string that reaches the pattern loop is
`/signup/user` — exactly `userSignupPattern` (line 53). For
`/{applicationtokenid}/{userTokenId}/user`, after the strip it's still
`/{userTokenId}/user`, which is why that shape falls through to the Tier-2 branch
(lines 146-168) instead of matching anything in the open-path array.

## Deciding which branch your new endpoint needs

**A. Needs real end-user identity (most "write" / per-user endpoints):**
Give the resource class a JAX-RS path shaped
`/{applicationtokenid}/{usertokenid}/your-resource` (two leading path params).
Do **not** add anything to `patternsWithoutUserTokenId`. Tier 2 extracts the
token id as path element #2 via `findPathElement(pathInfo, 2)` (lines 147-148,
184-193) and calls `securityTokenHelper.getUserToken(usertokenId)` — if that
comes back null or too short, it's a 401 (line 153-155). Before shipping, manually
check your new post-strip path against every existing entry in
`patternsWithoutUserTokenId` (line 54) — if one of them matches it by accident,
Tier 2 is skipped and nobody ever validates the user token segment you thought
you required. `pwPattern2 = "(.*)/reset/username/(.*)"` (line 41) is the live
example of a regex broad enough to do this: its leading `(.*)` means it matches
*any* path that merely ends in `/reset/username/<anything>`, regardless of what
comes before. Don't model a new pattern on it.

**B. App-level only, no per-user token in the path (auth/signup/password/listing-style endpoints):**
Add a new `public static final String` pattern constant next to the existing
ones (lines 38-53) and append it to the `patternsWithoutUserTokenId` array
(line 54). Write the regex against the *post-strip* string from the section
above, and make it as narrow as the real path — anchor on literal segments,
avoid a leading `.*`/`.+`, and don't reuse one of the existing patterns' names
as a template without checking what it actually matches. `Pattern.matches()`
is used (`Pattern.compile(pattern).matcher(path).matches()`, line 132), which
requires matching the **entire** string — so `/applications` (exact) can never
accidentally match `/applications/find/5`, but a careless extra `.*` can match
far more than your one new endpoint.

**A note on "ordering":** the array is checked with a plain `for` loop and the
first match wins, but because every pattern uses `matches()` (full-string,
effectively already anchored), *which* pattern matches first never changes
whether the path is let through — it's an OR of independent checks, not a
priority list. What actually matters is each pattern's **breadth**, not its
position in the array. The visible duplication in the names
(`applicationSearchPatten` / `applicationSearchPatten_` /
`applicationSearchPatten2` / `applicationSearchPatten2_`) is there because
sibling JAX-RS routes in `ApplicationsResource` have genuinely different URL
shapes for what looks like the same operation (see
`whydah-uib-rest-endpoint-duplication-traps` for why `/{userTokenId}/applications/find/{q}`
and `/applications/find/{q}` are two different, intentionally-different-auth
routes on the same class) — if your new endpoint has more than one entry
point shaped like that, expect to need more than one pattern, not one clever
one.

**C. Truly no auth at all, not even Tier 1:** this is `/health` only, and it's
handled by two separate, explicit checks — `isHealthPath()` in `doFilter`
(lines 236, 253) and the `HEALH_PATH` check at the top of
`authenticateAndAuthorizeRequest` (lines 100-103) — not by anything in
`patternsWithoutUserTokenId`. If you think your new endpoint needs this, it
almost certainly doesn't; `patternsWithoutUserTokenId` already means "skip
end-user verification," which is nearly always what people actually want.

## Verifying it before you ship

`authenticateAndAuthorizeRequest` is package-visible, so you can call it directly
from a test in `net.whydah.identity.security`, the way `SecurityFilter2Test`
does — that class (not `SecurityFilterTest`, which is annotated `@Ignore` at the
class level and does not run) is the live template to copy:

```java
assertNull(securityFilter.authenticateAndAuthorizeRequest("/appTokenIdUser/your/new/open/path"));
```

Two state gotchas that will make a test lie to you:

- `isCI` (line 61, set via `SecurityFilter.setCIFlag(true)`, called from both
  `init()` and directly in `SecurityFilter2Test.setup()`) is a **static**
  field. Once anything in the JVM sets it true, `requestViaUas()` (line
  317-319) returns `true` unconditionally for the rest of that test run — so a
  test asserting `chain.doFilter(...)` was called is proving your Tier-2 regex
  works, not that your endpoint actually requires a valid
  `uas-app-credentials` header. If you need to assert Tier 1 behavior, test
  `requestViaUas`/`doFilter` in isolation with `isCI` false, or don't rely on
  `chain.doFilter` firing as proof Tier 1 ran.
- `ApplicationMode.skipSecurityFilter()` (checked at lines 105 and 223)
  disables **both** tiers when the `CONSTRETTO_TAGS` env/property contains
  `NO_SECURITY_FILTER`. A passing manual run under that tag tells you nothing
  about whether your new path/pattern is correct — it tells you the filter
  was turned off.
