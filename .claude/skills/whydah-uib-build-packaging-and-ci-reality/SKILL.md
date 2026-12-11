---
name: whydah-uib-build-packaging-and-ci-reality
description: Explains what `mvn package` actually produces in UIB's target/ (shaded jar vs. appassembler/JSW tree vs. assembly zip — which one is really run in prod) and reconciles three disagreeing build-environment signals (.travis.yml's zulu-8/Java 8 matrix, CLAUDE.md's "Java 11+" claim, and pom.xml's real `maven.compiler.release=21`). Use this when deciding which target/ artifact to run or ship, when a build/test command fails with a Java version error, or when CLAUDE.md's tech-stack claim needs to be checked against the actual POM.
---

# UIB build, packaging, and CI reality

## The three disagreeing build signals — pom.xml wins

- `.travis.yml` installs `zulu-8` (Java 8) and runs `mvn clean test -Dcheckstyle.skip=true` on it.
- `CLAUDE.md` says "Language: Java 11+".
- `pom.xml` (root, lines ~39-41) sets `maven.compiler.source`/`target`/`release` to **21**.

The POM is ground truth: `maven-compiler-plugin` uses `<release>21</release>` (reasserted again in the plugin's own `<configuration>` at line ~522). A `javac` from a zulu-8 JDK cannot honor `--release 21` at all — the `.travis.yml` matrix is stale and cannot actually build this POM as it stands today. Nothing in the repo points at GitHub Actions or Travis as the live CI: `.github/workflows/sign-kcp.yml` only signs `knowledge.yaml` on push to main/master, it doesn't build or test. The real CI is the Jenkins badge in `README.md` (`jenkins.cantara.no/buildStatus/icon?job=Whydah-UserIdentityBackend`), confirmed by `git log` showing `[maven-release-plugin] prepare release ...` commits authored by `<Jenkins>` — but that Jenkins job's own config is not in this repo, so you can't inspect it here. If you need to actually build/test locally, use a JDK 21 toolchain and ignore both `.travis.yml` and the "Java 11+" line in `CLAUDE.md`; neither reflects what the POM requires.

## What `mvn clean package` actually leaves in target/

Three plugins are all bound to the **same `package` phase** and all fire on every build, producing three different "the artifact" candidates plus leftovers. Don't grab the first jar you see.

1. **`maven-shade-plugin` (v3.5.0)** → `target/UserIdentityBackend-<version>.jar`
   - This is the real runnable uber-jar: manifest `Main-Class: net.whydah.identity.Main` (set via the `ManifestResourceTransformer`), `junit:junit` excluded from the shaded classes, plus `ServicesResourceTransformer` and two `AppendingTransformer`s merging `META-INF/spring.handlers` / `spring.schemas` across dependencies (needed because multiple Spring jars ship their own copies of those files — a naive shade without the appending transformers would silently drop beans).
   - The plugin also writes `target/original-UserIdentityBackend-<version>.jar` (pre-shade, no deps, **not directly runnable**) and a `dependency-reduced-pom.xml` at repo root (gitignored) — don't confuse either with the runnable jar.
   - This is the jar `scripts/start-service.sh` and `CLAUDE.md`'s own "Run" section (`java -jar target/UserIdentityBackend-*.jar`) actually expect, and the one `README.md`'s `update-service.sh` downloads from `mvnrepo.cantara.no` and symlinks to `UserIdentityBackend.jar` for prod.

2. **`appassembler-maven-plugin` (v2.1.0, goal `generate-daemons`)** → `target/jsw/UserIdentityBackend/`
   - Same `Main-Class: net.whydah.identity.Main`, but packaged completely differently: `repositoryLayout=flat`, so it writes every dependency as an **individual jar** into `target/jsw/UserIdentityBackend/repo/` (no shading) plus JSW (Java Service Wrapper) launch scripts/binaries for `windows-x86-64` under `bin/`, driven by `jvmSettings` baking in `-DIAM_MODE=PROD -DIAM_CONFIG=config_override/useridentitybackend.PROD.properties` and a 32M/512M heap.
   - You cannot `java -jar` anything useful straight out of this tree — the individual dep jars in `repo/` aren't executable and there's no fat jar here. Treat this whole directory as an input to step 3, not a deliverable on its own.

3. **`maven-assembly-plugin` (custom descriptor `src/main/assembly/assembly.xml`, `appendAssemblyId=false`)** → `target/UserIdentityBackend.zip`
   - Zips up exactly the `target/jsw/UserIdentityBackend` tree from step 2, plus `src/main/assembly/config_override` (as `/config_override`) and example configs from `dist/config` + `src/main/resources/*.properties` (as `/config_examples`).
   - This is the Windows-service-wrapper distribution. Nothing in this repo wires it into an actual deploy step (no `Jenkinsfile`, no `distributionManagement`/`build-helper-maven-plugin` attach-artifact here — that machinery, if any, lives in the `no.cantara.emi:parent:8` parent POM, which isn't checked in). If you're chasing "what does the Jenkins job actually publish," this zip is a plausible candidate but **unverified from inside this repo** — don't assert it's what ships without checking the Jenkins job config itself.

**Practical rule of thumb:** for running UIB locally or in a script, use the shaded jar from step 1 (`target/UserIdentityBackend-<version>.jar`), matching `scripts/start-service.sh`. If you instead `cd target/jsw/UserIdentityBackend` expecting a self-contained jar, you'll find a `repo/` full of loose dependency jars and no single runnable file — that's the appassembler/JSW path, not a shortcut to the same thing.

## Checkstyle is explicitly skipped in CI

`.travis.yml`'s only build command is `mvn clean test -Dcheckstyle.skip=true` — even on the (stale) Java 8 leg, checkstyle was never actually enforced in that pipeline. Don't assume a clean Travis-style run implies checkstyle passes; it was never run.
