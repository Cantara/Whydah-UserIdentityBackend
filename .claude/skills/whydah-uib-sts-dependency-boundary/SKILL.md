---
name: whydah-uib-sts-dependency-boundary
description: Explains how UIB calls OUTWARD to STS (via SecurityTokenServiceClient and Admin-SDK Command objects) to validate user tokens and report threat signals, and what actually happens when STS is unreachable or slow — including that SecurityFilter's catch-all can fail the request OPEN rather than closed, and that hystrix-core is a dead pom.xml dependency with zero usage in UIB's own code. Use this when debugging UIB auth failures/timeouts tied to STS being down, reviewing or changing SecurityFilter/SecurityTokenServiceClient, or before assuming any circuit-breaker/timeout protection exists around UIB's outbound STS calls.
---

# UIB → STS outbound dependency boundary

UIB is normally documented as something STS/UAS call *into* (see `whydah-uib-development`,
`whydah-core-backend`). This skill covers the other direction: UIB's own outbound calls to STS,
and what happens on the failure path. Every claim below was verified by reading
`src/main/java/net/whydah/identity/...` in this repo; nothing here is inferred from the
Admin-SDK's internals (UIB pins `whydah.admin.sdk.version=3.1.8` in `pom.xml`, which is older
than and not necessarily structurally identical to the Admin-SDK repo's current `master`).

## The one outbound client: `SecurityTokenServiceClient`

`src/main/java/net/whydah/identity/user/authentication/SecurityTokenServiceClient.java` is the
only place UIB talks to STS. It holds a static `WhydahApplicationSession2 was`, lazily created
in `getWAS()` from an `ApplicationCredential` looked up via `ApplicationService` for
`MY_APPLICATION_ID` (constructor arg, Constretto key `my_applicationid`, default `"2210"`).

Two outbound call shapes exist, and they behave differently on failure:

- **Session bootstrap** (`getWAS()`, lines 83–100): wraps `WhydahApplicationSession2.getInstance(...)`
  in `try { ... } catch (Exception e) { log.warn(...) }`. On failure `was` stays `null` and stays
  `null` on every subsequent call — `getWAS()` only retries if `was == null`, so a one-time STS
  failure during the async startup task (kicked off in the constructor via a single-thread
  `ExecutorService`, lines 41–47) does NOT get retried by the constructor itself; it only recovers
  the next time something calls `getWAS()` again (e.g. per-request via `getUserToken`/`SecurityFilter`).

- **Token validation** (`getUserToken(String usertokenid)`, lines 65–81): **not** wrapped in any
  try/catch of its own.
  ```java
  String userTokenXML = new CommandGetUserTokenByUserTokenId(
          URI.create(was.getSTS()), was.getActiveApplicationTokenId(),
          was.getActiveApplicationTokenXML(), usertokenid).execute();
  ```
  This is a synchronous Admin-SDK Command object (`net.whydah.sso.commands.userauth.CommandGetUserTokenByUserTokenId`),
  called with `.execute()` — blocking, and whatever it throws on an unreachable/slow STS propagates
  straight out of `getUserToken()` to its caller.

A second Command, `net.whydah.sso.commands.threat.CommandSendThreatSignal`, is used from
`ApplicationAuthenticationEndpoint.notifyFailedAttempt()` (line 95) — but with `.queue()`, not
`.execute()`: fire-and-forget, so a dead STS there just drops the threat-signal report, with no
blocking and no exception back to the caller. Don't assume `.execute()` call sites behave the
same way; check which method is used.

## The real risk: SecurityFilter can fail OPEN on an STS exception

`src/main/java/net/whydah/identity/security/SecurityFilter.java`, `authenticateAndAuthorizeRequest()`
(lines ~145–168), is where `getUserToken()`'s unguarded `.execute()` call actually lands:

```java
try {
    String applicationTokenId = findPathElement(pathInfo, 1).substring(1);
    String usertokenId = findPathElement(pathInfo, 2).substring(1);
    if (applicationTokenId != null) {
        if (!applicationTokenId.equalsIgnoreCase(securityTokenHelper.getActiveUibApplicationTokenId())) {
            UserToken userToken = securityTokenHelper.getUserToken(usertokenId);
            if (userToken == null || userToken.toString().length() < 10) {
                return HttpServletResponse.SC_UNAUTHORIZED;
            }
            Authentication.setAuthenticatedUser(userToken);
        } else {
            log.info("UIB is calling itself - shuld be OK");
        }
    } else {
        return HttpServletResponse.SC_UNAUTHORIZED;
    }
} catch (Exception e) {
    log.info("Unable to find expected elements in request path (applicationtokenid/userTokenId/) pathInfo: {}", pathInfo);
}
return null;   // null == "no auth error" == request is allowed through
```

That `catch (Exception e)` was written for path-parsing failures (`findPathElement(...).substring(1)`
NPEs when a path segment is missing) — but it also catches whatever
`securityTokenHelper.getUserToken(usertokenId)` throws if the `CommandGetUserTokenByUserTokenId.execute()`
call blows up because STS is unreachable/times out/returns garbage. Either way the method falls
through to `return null`, and `null` from `authenticateAndAuthorizeRequest()` means "pass the
request through" (see `doFilter()`, lines 244–251: `statusCode == null` → `chain.doFilter(...)`).

**Net effect:** for a request on a path that needs user-token verification, if the STS call
inside that try-block throws for *any* reason — including STS being down — the log line is the
misleading path-parsing message, and the request is not rejected with 401, it is forwarded to the
downstream resource with no authenticated user set via `Authentication.setAuthenticatedUser()`.
Whether that's actually exploitable depends on whether the downstream resource itself checks
`Authentication.getAuthenticatedUser()` before acting — but SecurityFilter's own contract (reject
on auth failure) is not what's happening on this exception path. If you're investigating an
auth-bypass report or an STS-outage incident, this try/catch is the first place to look, and this
is the behavior to reproduce/confirm with a test (e.g. a fake `SecurityTokenServiceClient` whose
`getUserToken()` throws), not something to assume away.

Contrast this with the two STS-calling methods in the SAME file that swallow exceptions safely:
`notifyFailedAttempt()`/`notifyFailedAnonymousAttempt()` (lines ~289–309) each wrap their
`getWAS().reportThreatSignal(...)` call in its own local `try { ... } catch (Exception e) { log.warn(...) }`
and don't affect the auth decision — those are fine. The auth-path bug above is specifically in
`authenticateAndAuthorizeRequest()`'s try-block being broader than the path-parsing it was meant to guard.

## `/health` does not continuously probe STS

`HealthResource.isHealthy()` (`src/main/java/net/whydah/identity/health/HealthResource.java`,
line 52) reports unhealthy only via `securityTokenServiceClient.getWAS() == null` — i.e. whether
the *cached* `WhydahApplicationSession2` object exists, not a live round-trip to STS done at
request time. If STS went down after a successful initial session bootstrap, `/health` can keep
reporting healthy (`getWAS()` returns the stale, already-non-null session object) while
`getUserToken()` calls are actually failing. Don't use `/health` as a proxy for "STS is currently
reachable from UIB."

## hystrix-core: a dead dependency, not a safety net

`pom.xml` declares Hystrix as a direct dependency:
```xml
<hystrix.version>1.5.18</hystrix.version>
...
<groupId>com.netflix.hystrix</groupId>
<artifactId>hystrix-core</artifactId>
<version>${hystrix.version}</version>
```
But `grep -rn "Hystrix\|hystrix" --include="*.java" src/` across this entire repo returns **zero
matches** — no `@HystrixCommand`, no `HystrixCommand` subclass, no import, nothing in UIB's own
`src/main` or `src/test`. The dependency is pulled in but unused at this layer.

**Do not assume a circuit breaker, timeout, or fallback exists around UIB's outbound STS calls
because hystrix-core is on the classpath.** Any resilience behavior you observe (or don't) on
`getUserToken()`/`CommandGetUserTokenByUserTokenId.execute()` is coming from whatever the pinned
Admin-SDK version (`whydah.admin.sdk.version` = `3.1.8` in this `pom.xml`) implements inside its
own Command base classes — that's a separate, compiled dependency, not something visible or
controllable from UIB's source, and not something this skill verifies (the Admin-SDK repo's
current `master` is a different, later version where the equivalent class names and package
layout have already diverged, so don't extrapolate from reading that repo's `master` either —
check the actual `3.1.8` jar/sources if you need to know what it really does on a timeout).
If UIB needs a real circuit breaker around its STS calls, it has to be added at this layer; it
isn't there today, declared dependency notwithstanding.

## Quick checklist for anyone touching this boundary

- Treat `getUserToken()` as capable of throwing; any new caller needs its own catch, don't rely
  on `SecurityFilter`'s.
- If you fix `authenticateAndAuthorizeRequest()`'s overly-broad catch, make the STS-failure path
  explicitly return `SC_UNAUTHORIZED` (or a 5xx) instead of falling through to `return null`.
- Don't cite `hystrix.version`/`hystrix-core` in `pom.xml` as evidence of resilience in a PR
  review or incident writeup — grep for actual usage first.
- `/health` tells you whether session bootstrap succeeded once, not whether STS is reachable now.
