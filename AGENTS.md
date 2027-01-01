# JUDO Eclipse Packaging Project (EPP) Common - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-epp-common
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.9 with Tycho 4.0.13

1. Assembles a curated P2 update site of Eclipse features for JUDO Eclipse-based products
2. Provides a common OSGi plugin bundle with branding, splash screens, and a "Contribute" menu command
3. Packages the plugin into an Eclipse feature alongside Eclipse Platform, M2E Logback, and M2E PDE
4. Aggregates 100+ Eclipse features (EMF, Sirius, Xtext, JDT, DataTools, EGit, M2E, etc.) into a single installable repository
5. Targets five platform environments: Linux x86_64/aarch64, Windows x86_64, macOS x86_64/aarch64

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-epp-common/
├── common/                 # Main Eclipse plugin (OSGi bundle)
│   ├── src/                # Java source (ContributeHandler)
│   ├── META-INF/           # OSGi bundle manifest
│   ├── plugin.xml          # Eclipse extension points
│   ├── icons/              # Plugin icons
│   └── splash/             # Splash screen resources
├── common-feature/         # Eclipse feature definition
│   ├── feature.xml         # Feature contents and dependencies
│   └── p2.inf             # P2 provisioning instructions
├── common-site/            # P2 update site (repository)
│   └── category.xml        # Site category and feature listing
├── .github/workflows/      # CI/CD pipeline definitions
├── .mvn/                   # Maven wrapper and JVM config
└── pom.xml                 # Parent POM with all build configuration
```

## Core Modules

### Plugin Layer

| Module | Type | Purpose |
|--------|------|---------|
| `common/` | `eclipse-plugin` | OSGi bundle `hu.blackbelt.judo.eclipse.epp.package.common` — contains `ContributeHandler` (opens Eclipse contribute page), branding resources (splash screens, icons), and about dialog content |

### Packaging Layer

| Module | Type | Purpose |
|--------|------|---------|
| `common-feature/` | `eclipse-feature` | Bundles the common plugin with Eclipse Platform, M2E Logback, and M2E PDE features into an installable unit |
| `common-site/` | `eclipse-repository` | Aggregates all features into a P2 update site for distribution — includes EMF, Sirius, Xtext, JDT, EGit, DataTools, M2E, PlantUML, AsciiDoctor, and many more |

## Technology Stack

### Core Technologies
- **Eclipse Tycho 4.0.13** — Maven plugin for building Eclipse plugins, features, and P2 repositories
- **OSGi** — Module system for the Eclipse plugin runtime
- **Eclipse P2** — Provisioning and update system for Eclipse installations
- **SWT** — Standard Widget Toolkit for UI components
- **Eclipse Command Framework** — Extension point system for UI commands and menus

### Build & Quality
- **Maven 3.9.9** with Maven Wrapper (`./mvnw`)
- **JaCoCo 0.8.16** — Code coverage
- **SonarQube** — Code quality analysis (sonar-maven-plugin 3.9.1.2184)
- **Flatten Maven Plugin 1.3.0** — CI-friendly version resolution (`${revision}`)
- **Lombok 1.18.48** — Annotation processing (available but minimally used)
- **Logback 1.5.12** — Test logging

### P2 Repository Dependencies
- Eclipse 2025-03 release train
- Eclipse Orbit 4.35.0
- Sirius 7.4.10
- M2E 2.6.1
- ECF 3.16.2
- Ecoretools 3.4.0
- EMF JSON Jackson 2.2.0

## Build Commands

```bash
# Full build (all modules)
./mvnw clean install

# Build a specific module
./mvnw -pl common clean install
./mvnw -pl common-feature clean install
./mvnw -pl common-site clean install

# Skip tests
./mvnw clean install -DskipTests

# Run tests only
./mvnw clean test

# Build only parent POM (skip all modules)
./mvnw -DskipModules=true clean install

# Update license headers
./mvnw -Pupdate-source-code-license process-sources

# Generate documentation with PlantUML diagrams
./mvnw -Pgenerate-github-asciidoc-diagrams clean process-resources
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Default — includes common, common-feature, common-site. Deactivate with `-DskipModules=true` |
| `sign-artifacts` | GPG-signs artifacts using `sign-maven-plugin` |
| `release-judong` | Deploys to JUDO Nexus (snapshots and releases) |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH with auto-release |
| `release-dummy` | Deploys to local filesystem `/tmp/` for testing |
| `generate-github-asciidoc-diagrams` | Generates HTML docs with PlantUML via asciidoctor-maven-plugin |
| `update-source-code-license` | Updates EPL-2.0 license headers in all source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM — all P2 repository URLs, Tycho version, build profiles, plugin management |
| `common/META-INF/MANIFEST.MF` | OSGi bundle metadata — symbolic name, version, required bundles, execution environment |
| `common/plugin.xml` | Eclipse extension points — commands, menu contributions, command images |
| `common/plugin.properties` | Localized strings for plugin UI elements |
| `common/build.properties` | Controls which files are included in the plugin JAR |
| `common-feature/feature.xml` | Feature definition — included features and plugins |
| `common-feature/p2.inf` | P2 touchpoint instructions for feature installation |
| `common-site/category.xml` | P2 site definition — all features and bundles in the update site |
| `.mvn/jvm.config` | JVM args for Maven: 2GB heap, module opens for OSGi compatibility |
| `.mvn/extensions.xml` | Maven Wagon extensions (file, WebDAV) for artifact transport |
| `logback-test.xml` | Logging configuration for test execution |

## Development Environment

**Required:**
- Java 21 JDK (Zulu JDK recommended)
- Maven 3.9.9+ (or use `./mvnw`)

**JVM Configuration** (automatically applied via `.mvn/jvm.config`):
- Minimum 1GB, maximum 2GB heap
- `--add-opens java.base/java.lang=ALL-UNNAMED` for OSGi runtime compatibility
- P2 mirrors disabled (`-Dtycho.disableP2Mirrors=true`)

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master` (latest released sources)
- **Versioning:** 4.35.0-SNAPSHOT (CI-friendly via `${revision}` property)
- **Branch naming:** `feature/JNG-NUMBER_summary`, `bugfix/JNG-NUMBER_summary`, `hotfix/JNG-NUMBER_summary`
- **Every commit must include a JIRA ticket number** (`JNG-xxx` format)
- PRs target `develop` except for release merges to `master`

## Important Notes

1. This is a **Tycho/P2 project**, not a standard Maven Java project — dependencies resolve from P2 repositories, not Maven Central
2. The `${revision}` property in pom.xml enables CI-friendly versioning; the `flatten-maven-plugin` resolves it during build
3. The `common` bundle uses `Eclipse-BundleShape: dir` — it deploys as an exploded directory, not a JAR
4. P2 repository URLs in `pom.xml` are pinned to specific versions (e.g., Eclipse 2025-03, Orbit 4.35.0) — updating Eclipse target versions requires changing these URLs
5. The `category.xml` in `common-site` is the master list of everything included in the update site — adding/removing Eclipse features requires editing this file
6. CI runs on a self-hosted `judong` runner with a 120-minute timeout

## Related Documentation

- [README.md](README.md) — Project overview and module descriptions
- [CONTRIBUTING.md](CONTRIBUTING.md) — Setup instructions and contribution guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline details, branching strategy, and version numbering

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a new file in
`src/` without a row, a new source directory in `src/` without an `AGENTS.md`, and a row that names a missing file.
Files in the repository root are not checked. With `--mode warn` in the workflow it only reports, with `--mode fail`
it fails the pull request. Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop`
(`origin/master` in a repository without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
