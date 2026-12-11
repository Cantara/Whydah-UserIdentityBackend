---
name: whydah-uib-test-infrastructure-conventions
description: Explains the embedded Jetty+HSQLDB integration-test harness in Whydah-UserIdentityBackend (the per-class Main(port).startJetty()/stop() pattern, rest-assured conventions, the mockito-extensions mock-maker-subclass plugin file, and the dual SecurityFilterTest/SecurityFilter2Test pattern). Use this when writing or debugging a new *EndpointTest/*ResourceTest integration test class, when a Mockito mock of a final class/method behaves unexpectedly, or when deciding whether to add a test to SecurityFilterTest vs SecurityFilter2Test.
---

# UIB test infrastructure conventions

Mechanics of the integration-test harness in `Whydah-UserIdentityBackend` — the parts
`whydah-uib-development` only lists by class name. Read that skill first for the domain
model; this one is about how the tests actually boot and run.

## The embedded Jetty + HSQLDB harness

Every REST-level integration test (`ApplicationResourceTest`, `ApplicationsResourceTest`,
`ApplicationAuthenticationEndpointTest`, `UserAuthenticationEndpointTest`,
`UserAdminTest`, `PasswordResourceEndpointTest`, `PasswordResource2EndpointTest`,
`IamDataImporterTest`, `EmbeddedJsonApplicationFileImportTest`) follows the same
`@BeforeClass`/`@AfterClass` shape, built directly on `net.whydah.identity.Main`:

```java
@BeforeClass
public static void startServer() {
    ApplicationMode.setTags(ApplicationMode.CI_MODE, ApplicationMode.NO_SECURITY_FILTER);
    ConstrettoConfiguration configuration = new ConstrettoBuilder()
            .createPropertiesStore()
            .addResource(Resource.create("classpath:useridentitybackend.properties"))
            .addResource(Resource.create("file:./useridentitybackend_override.properties"))
            .done().getConfiguration();

    FileUtils.deleteDirectory(configuration.evaluateToString("roledb.directory"));
    dataSource = initBasicDataSource(configuration);          // local helper, same shape as Main.initBasicDataSource
    new DatabaseMigrationHelper(dataSource).cleanDatabase();
    new DatabaseMigrationHelper(dataSource).upgradeDatabase(); // Flyway migrations from src/main/resources/db/migration

    main = new Main(6646);        // hardcoded port, see "Port registry" below
    main.startJetty();            // blocks until Jetty is accepting connections; does NOT call joinJetty()
    RestAssured.port = main.getPort();
    RestAssured.basePath = Main.CONTEXT_PATH;   // "/uib"
}

@AfterClass
public static void stop() {
    if (main != null) main.stop();
    if (!dataSource.isClosed()) dataSource.close();
}
```

`Main.startJetty()` is the production startup path (same code `Main.main()` uses), minus
`joinJetty()` — tests never call `joinJetty()` since that blocks the thread forever. `Main`
exposes `startJetty()`, `stop()`, `getPort()` and the static helper
`Main.initBasicDataSource(ConstrettoConfiguration)` as public specifically so tests can
reuse them instead of duplicating server bootstrap.

### Port registry — ports are hardcoded, not allocated

Each test class picks its own literal port for `new Main(port)`. Several classes **reuse
the same port**:

| Port | Classes |
|------|---------|
| 6644 | `WadlAndWelcomePageTest` (class is `@Ignore`d — never actually runs) |
| 6645 | `ApplicationAuthenticationEndpointTest` |
| 6646 | `ApplicationResourceTest` |
| 6647 | `ApplicationsResourceTest` |
| 6648 | `EmbeddedJsonApplicationFileImportTest` |
| 6649 | `IamDataImporterTest`, `UserAuthenticationEndpointTest` |
| 6653 | `UserAdminTest`, `PasswordResourceEndpointTest`, `PasswordResource2EndpointTest` |

This only works because Surefire runs classes sequentially in one fork by default (no
`forkCount`/`parallel` override in `pom.xml`'s `maven-surefire-plugin` config — it only
sets `argLine` for the Mockito/byte-buddy agent). Each class's `@AfterClass` stops Jetty
before the next class starts. If you ever add `parallel` test execution, these shared
ports will collide and fail intermittently. When adding a new test class, either reuse an
existing free port from the table or pick a new one — there is no central allocator.

## Config loading: the tag-activated override is a silent no-op

Tests load config the same way `Main` does:
```java
.addResource(Resource.create("classpath:useridentitybackend.properties"))
.addResource(Resource.create("file:./useridentitybackend_override.properties"))
```
The repo root only has a file named `useridentitybackend.override.properties` (**dot**,
not underscore) — there is no `useridentitybackend_override.properties` on disk anywhere
in the repo. So for every test run from the repo root, that second `Resource.create(...)`
resolves to a file that doesn't exist, and effectively contributes nothing. Whatever
config tests get comes entirely from `src/main/resources/useridentitybackend.properties`
plus whichever Constretto tags are active.

This matters because most integration tests call
`ApplicationMode.setTags(ApplicationMode.CI_MODE, ...)` before building the config, which
sets the `CONSTRETTO_TAGS` system property to include `CI`. That activates the `@CI.`
prefixed keys in `useridentitybackend.properties`, e.g.:
```
@CI.roledb.directory=target/data/hsqldb
@CI.roledb.jdbc.url=jdbc:hsqldb:file:target/data/hsqldb/roles
```
So under `CI_MODE` the role DB is a **file-based** HSQLDB under `target/data/hsqldb/roles`,
not a true in-memory database — despite `ApplicationResourceTest`'s class javadoc calling
it "the in-mem HSQLDB". (`UserAuthenticationEndpointTest` instead loads
`classpath:useridentitybackend-test-override.properties`, which really does set
`roledb.jdbc.url=jdbc:hsqldb:mem:role` — so "in-memory vs file-based HSQLDB" depends on
which properties resource a given test class added, not on a repo-wide convention.)
`ApplicationMode.setTags`/`clearTags` just set/clear the `CONSTRETTO_TAGS` system
property (see `net.whydah.identity.config.ApplicationMode`) — it's global JVM state, so a
test that forgets to reset tags can leak its mode into the next test class in the same
fork.

## rest-assured conventions

The common call shape, used across `ApplicationResourceTest`, `ApplicationsResourceTest`,
`UserAuthenticationEndpointTest`, etc.:
```java
Response response = given()
        .body(json).contentType(ContentType.JSON)
        .log().everything()
        .expect()
        .statusCode(javax.ws.rs.core.Response.Status.OK.getStatusCode())
        .log().ifError()
        .when()
        .post(path, appToken1, userTokenID1);   // path params are varargs on the path template
```
Always logs the full request/response (`.log().everything()`), and logs again only on a
non-2xx mismatch (`.log().ifError()`), rather than wrapping assertions separately — the
statusCode check lives in the `.expect()`/`.statusCode()` chain, not a follow-up
`assertEquals`. Path templates use `{placeholders}` (`/{applicationtokenid}/{userTokenId}/application`)
with values passed positionally as trailing varargs to the HTTP verb call, not substituted
into the string.

`ApplicationResourceTest` and `ApplicationsResourceTest` are `@FixMethodOrder(MethodSorters.NAME_ASCENDING)`
with methods named `t01_...`, `t05_...`, `t10_...` etc. — a deliberately stateful CRUD
sequence (create → get → update → delete → get-404) sharing instance/class fields
(`appId1FromCreatedResponse`, `app`) across test methods. The zero-padded, gapped numbering
(`t01`, `t05`, `t10`, `t15`...) leaves room to insert a step later without renumbering
everything. Other endpoint tests (`UserAuthenticationEndpointTest`, `UserAdminTest`,
`PasswordResourceEndpointTest`) don't use this pattern — their `@Test` methods are
independent and don't rely on ordering.

## `mockito-extensions/org.mockito.plugins.MockMaker`

`src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker` contains a single
line: `mock-maker-subclass`. This forces Mockito back to the classic subclass-based mock
maker — it **cannot mock final classes or final/static methods** — overriding whatever
Mockito 5.5.0 (the version pinned in `pom.xml`) would otherwise pick by default.

Notably, the Surefire `argLine` in `pom.xml` is configured as if the project expected the
*inline* mock maker instead: it explicitly adds `-javaagent:.../byte-buddy-agent-1.14.6.jar`
plus a long list of `--add-opens java.base/...=ALL-UNNAMED` module-opens. Those flags exist
to let Mockito's inline maker self-attach and instrument JDK classes — the subclass maker
needs neither the agent nor the opens. If you're adding a test that needs to mock a final
class, a final method, or use `mockStatic(...)`, it will fail under this project's current
plugin file regardless of what the `argLine` suggests is supported; you'd need to either
refactor around the final type or change the `MockMaker` file (and understand why it was
set to `mock-maker-subclass` before doing so — that reason isn't recorded in the repo).

## The dual `SecurityFilterTest` / `SecurityFilter2Test` pattern

Both classes live in `net.whydah.identity.security` and construct the same
`SecurityFilter(SecurityTokenServiceClient, AuthenticationService, HealthCheckService)`,
but they are not duplicates of each other and are not both active:

- **`SecurityFilterTest`** has a **class-level `@Ignore`** — none of its `@Test` methods
  run in CI, ever (one method, `testSecuredTokenOkMissingGroup`, is additionally
  method-level `@Ignore`d, which is redundant given the class is already skipped). It
  drives the filter through the real Servlet contract: `securityFilter.init(null)` then
  `securityFilter.doFilter(mockRequest, mockResponse, mockChain)`, asserting on
  `verify(response).setStatus(...)` / `verify(chain).doFilter(...)`.
- **`SecurityFilter2Test`** has no class-level `@Ignore` and is the one that actually runs.
  It mostly bypasses the Servlet plumbing and calls the package-private
  `securityFilter.authenticateAndAuthorizeRequest(String pathInfo)` directly (returns
  `Integer` — `null` means "allowed through", non-null is the HTTP status to reject with).
  Only its last test, `testDoFilterAuthenticateAndAuthorizeRequestReturnsNull`, goes
  through `doFilter(...)` with mocked Servlet objects.

If you need a new SecurityFilter test, add it to `SecurityFilter2Test` — adding it to
`SecurityFilterTest` means it silently never executes.

**Static state gotcha:** `SecurityFilter.init(FilterConfig)` unconditionally calls
`SecurityFilter.setCIFlag(true)`, and `SecurityFilter2Test.setup()` also calls
`SecurityFilter.setCIFlag(true)` directly. `isCI` is a `private static boolean` on
`SecurityFilter`, so once anything in the JVM/fork has initialized a `SecurityFilter` or
called `setCIFlag(true)`, it stays `true` for every subsequent test in that fork — nothing
in the test suite ever calls `setCIFlag(false)`. This matters because
`SecurityFilter.requestViaUas(String)` short-circuits `isUAS = true` whenever `isCI` is
true, before it even looks at the supplied application-credential XML. A test written to
exercise the "not authenticated as UAS" branch of `requestViaUas` will pass or fail
depending on test *order* and *which other test classes already ran* in the same fork,
not on its own mock setup.

## Confidence

Verified directly by reading the files cited above in this checkout
(`/tmp/wt-skills-Whydah-UserIdentityBackend`, origin/master): `Main.java`,
`SecurityFilter.java`, `SecurityFilterTest.java`, `SecurityFilter2Test.java`,
`ApplicationResourceTest.java`, `UserAuthenticationEndpointTest.java`,
`WadlAndWelcomePageTest.java`, `ApplicationMode.java`, the property files under
`src/main/resources` and `src/test/resources`, `pom.xml`'s Surefire config, and the
`mockito-extensions` plugin file — including grepping the whole repo to confirm no file
named `useridentitybackend_override.properties` (underscore) exists. The one inferred
(not verified) claim is *why* `mock-maker-subclass` was chosen over the inline maker —
that reasoning isn't recorded anywhere in the repo, so it's flagged as an open question
rather than stated as fact.
