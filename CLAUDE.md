# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Your Task

There is a bug in the Solr JWT-Auth plugin. Source: `solr\modules\jwt-auth\src\java\org\apache\solr\security\jwt`. Tests: `solr\modules\jwt-auth\src\test\org\apache\solr\security\jwt`.

To prove that there is a bug, you must first create a new unit test that fails and exposes the problem.

The problem: claimsMatch only works with string-valued claims and it treats each configured value as a regex. In init(), Solr compiles every value in claimsMatch with Pattern.compile(...) (i.e., it expects a String/regex). GitHub When a request arrives, the plugin fetches the claim with getStringClaimValue(...) and applies the regex; if the claim isn’t a string (e.g., a JSON boolean), Jose4j throws MalformedClaimException and Solr returns 400 Invalid JWT. That exact logic is in the change that added claimsMatch (uses getStringClaimValue), so booleans blow up.

Do not fix the source code. For now, simply produce the new unit test that exposes the problem.

## Build Commands

Solr uses Gradle. All commands are run from the repository root.

```bash
# Build a dev distribution (creates solr/packaging/build/dev/)
./gradlew dev

# Run all tests
./gradlew test

# Run all validation checks including tests
./gradlew check

# Run validation checks without tests
./gradlew check -x test

# Run tests for a specific module
./gradlew -p solr/core test

# Run a single test class
./gradlew -p solr/core test --tests TestDemo

# Run tests matching a pattern
./gradlew -p solr/core test --tests "*RPTField*"

# Run tests in a package
./gradlew -p solr/core test --tests "org.apache.solr.index.*"

# Run test with a specific seed (for reproducing failures)
./gradlew -p solr/solrj test -Ptests.seed=DEADBEEF

# Format code (required before commits)
./gradlew tidy

# Prepare for PR: format, update licenses, run checks
./gradlew tidy updateLicenses check -x test

# Build documentation
./gradlew -p solr documentation

# Build Javadocs and Reference Guide
./gradlew buildLocalSite

# Create changelog entry (run from feature branch)
./gradlew writeChangelog
```

## Project Structure

### Core Modules (in `solr/`)
- **api**: JAX-RS annotated interfaces defining v2 API contracts; POJOs for request/response bodies
- **core**: Main Solr server code - handlers, cloud, indexing, search components
- **solrj**: Java client library for Solr
- **solrj-zookeeper**: SolrJ extensions for ZooKeeper integration
- **solrj-streaming**: Streaming expressions client
- **test-framework**: Base classes and utilities for Solr tests
- **webapp**: Admin UI web application
- **server**: Jetty server configuration and startup
- **packaging**: Creates runnable distributions

### Modules (in `solr/modules/`)
Optional plugins not in solr-core: `analysis-extras`, `clustering`, `extraction`, `jwt-auth`, `langid`, `ltr` (learning to rank), `sql`, `s3-repository`, `gcs-repository`, etc.

### Build Configuration (in `gradle/`)
- `testing/`: Test configuration including randomization, beasting, filtering
- `validation/`: Pre-commit checks (spotless, forbidden-apis, error-prone, ecj-lint)

## Architecture

### API Framework
Solr is transitioning from v1 (RequestHandler-based) to v2 (JAX-RS) APIs:
- **v1 APIs**: Implement `SolrRequestHandler`, configured in `solrconfig.xml`
- **v2 APIs**: JAX-RS interfaces in `api` module, implementations in `core` extending `JerseyResource`

For new v2 APIs:
1. Define interface in `org.apache.solr.client.api.endpoint` (api module)
2. Create POJOs in `org.apache.solr.client.api.model`
3. Implement in `org.apache.solr.handler` (core module)
4. Register via `getJerseyResources()` or in `CoreContainer.load`

### Core Components
- **CoreContainer**: Manages SolrCore instances, cluster-level APIs
- **SolrCore**: Single search index, per-core APIs, configured via `solrconfig.xml`
- **SolrCloud**: Distributed mode using ZooKeeper for coordination
- **Overseer**: Manages cluster state in SolrCloud (being replaced by distributed state updates)

### Key Packages in solr/core
- `cloud/`: SolrCloud coordination, leader election, state management
- `handler/`: Request handlers (search, update, admin, v2 API implementations)
- `search/`: Query parsing, faceting, highlighting, components
- `update/`: Document indexing, update processors
- `schema/`: Field types, schema management
- `core/`: SolrCore lifecycle, plugin loading

## Code Style

- Follow Google Java Style Guide (enforced by `./gradlew tidy`)
- IntelliJ and Eclipse plugins available for google-java-format
- Run Error Prone locally: `./gradlew check -Pvalidation.errorprone=true -x test`

## Testing

- Tests use randomization for reproducibility; check "reproduce with..." output on failure
- Test annotations: `@Nightly` (long-running), `@AwaitsFix` (known issues), `@Monster` (very slow)
- Filter by annotation: `./gradlew -p solr/core test -Ptests.filter=@Nightly`
- Beast (repeat) tests: `./gradlew -p solr/core beast -Ptests.dups=10 --tests TestName`
- Verbose output: `./gradlew -p solr/core test -Ptests.verbose=true --tests TestDemo`

## Changelog

Use YAML fragments instead of editing CHANGES.txt directly:
1. Create feature branch named like `SOLR-12345-description`
2. Run `./gradlew writeChangelog` to generate YAML in `solr/changelog/unreleased/`
3. Edit the YAML with user-focused description
4. Commit with your changes

## PR Guidelines

- One issue per PR; don't combine unrelated changes
- Don't reformat unrelated code
- Remove obsolete code entirely (don't comment it out)
- Include unit tests for bug fixes and new functionality
- PR title format: `SOLR-12345: Brief description`
