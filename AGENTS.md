<!--
  <meta:header>
    <meta:licence>
      Copyright (c) 2026, Manchester University (http://www.manchester.ac.uk/)

      This work is made available under the Creative Commons
      Attribution-ShareAlike 4.0 International licence.

      For details of the licence terms see:
      https://creativecommons.org/licenses/by-sa/4.0/
    </meta:licence>
  </meta:header>

  AIMetrics: [
      {
      "timestamp": "2026-08-26T12:21:45",
      "name": "Cursor CLI",
      "version": "2026.02.13-41ac335",
      "model": "Claude 4.6 Opus (Thinking)",
      "contribution": {
        "value": 100,
        "units": "%"
        }
      },
      {
      "timestamp": "2026-10-10T12:58:19",
      "name": "@deepseek-ai/dsh",
      "version": "0.2.0-rc.2",
      "model": "deepseek-flash",
      "contribution": {
        "value": 5,
        "units": "%"
        }
      },
      {
      "timestamp": "2026-12-22T11:10:00",
      "name": "@deepseek-ai/dsh",
      "version": "0.2.2-rc.5",
      "model": "deepseek-v4.1-flash-1017",
      "contribution": {
        "value": 5,
        "units": "%"
        }
      },
      {
      "interval": "2026-12-22T15:39:25/2026-12-22T15:43:12",
      "name": "@deepseek-ai/dsh",
      "version": "0.2.2-rc.5",
      "model": "deepseek-v4.1-flash-1017",
      "contribution": {
        "value": 7,
        "units": "%"
        }
      },
      {
      "interval": "2026-12-22T17:25:45/2026-12-22T17:26:01",
      "name": "@deepseek-ai/dsh",
      "version": "0.2.2-rc.5",
      "model": "deepseek-v4.1-flash-1017",
      "contribution": {
        "value": 1,
        "units": "%"
        }
      }
    ]
-->

# Calycopis-openapi

OpenAPI schema and generated client/server packages for the IVOA ExecutionBroker
web service (formerly known as Calycopis-schema).

## High-level overview

* This project defines the OpenAPI 3.1.0 schema for the IVOA Execution Broker web service and generates client and server packages from it.
* The schema is defined as a set of YAML files under `schema/v1.0/`, with `execution-broker.yaml` as the top-level entry point.
* A pre-processor (isobeon, a git submodule) resolves `$ref` references and merges the multi-file schema into a single output file used by the code generators.
* Code is generated for three targets: a Java Spring Boot server library (`calycopis-openapi-spring`), a Java client library (`calycopis-openapi-client`), and a Python client library (`calycopis_openapi_client`).
* Versions are driven from `config.yaml` via `bin/versions.sh`.

## Project structure

### Directory layout

* `schema/v1.0/` - The source OpenAPI 3.1.0 schema files.
  * `execution-broker.yaml` - Top-level schema entry point defining the web-service API paths.
  * `components.yaml` - Shared component definitions (execution requests, sessions, options, updates, etc.).
  * `messages.yaml` - Message types used in responses (`IvoaMessageItem`, `IvoaMessageList`).
  * `utils.yaml` - Reusable utility types (`IvoaNameValueMap`, `IvoaISO8601*`, `IvoaMinMax*`, `IvoaComputeUnitsEnum`).
  * `kinds/` - Concrete resource kind schemas, organised by category (compute, costs, data, executable, metrics, storage, volume).
* `isobeon/` - The schema pre-processor (Python, git submodule). Resolves `$ref` references and produces a single merged YAML file.
* `bin/` - Shell scripts for building the schema and all generated packages.
  * `versions.sh` - Reads `config.yaml` and exports the `CALYCOPIS_OPENAPI_*` version variables.
  * `buildschema.sh` - Runs the isobeon pre-processor to produce the combined schema.
  * `buildjavaspring.sh` - Builds the Java Spring server package.
  * `buildjavaclient.sh` - Builds the Java client package.
  * `buildpythonclient.sh` - Builds the Python client package.
* `codegen/java/spring/` - Maven project that generates the Java Spring Boot server classes from the schema.
* `codegen/java/client/` - Maven project that generates the Java client classes from the schema.
* `codegen/python/client/` - Maven project that generates the Python client package.
  * `wrappers/` - Hand-written wrapper layer (`execution_client.py`, `models.py`) providing a higher-level API on top of the generated client.
  * `target/` - Output directory for the generated Python client package (generated, not committed).
* `config.yaml` - Project configuration: schema path/version, Java Spring version, Python version.
* `.github/workflows/` - GitHub Actions workflows for building and publishing the packages.
* `notes/` - Development session notes.
* `agents/rules/` - Coding rules for AI-assisted development (licence headers, copyright year, AIMetrics, unexpected behaviour).
* `agents/plans/` - Plan documents for agent-driven implementation work, named `YYYYMMDD-NN-<kebab-slug>-<id8>.plan.md` with Status and AI metrics sections (see [`agents/rules/plan-documents.mdc`](agents/rules/plan-documents.mdc)).

## Coding rules

The rules in [`agents/rules/`](agents/rules/) apply to every file an agent
creates or modifies, and to every agent commit message.

| Rule | Requirement |
|---|---|
| [`licence-header.mdc`](agents/rules/licence-header.mdc) | Every new source file starts with a licence header: the GPL for code, and CC-BY-SA 4.0 for `schema/`, `bin/`, `.github/workflows/` and the repository root files, because an upstream project requires it. |
| [`copyright-year.mdc`](agents/rules/copyright-year.mdc) | When a file carrying a `<meta:licence>` block is modified, bump its `Copyright (C) YYYY` to the current year. |
| [`ai-metrics.mdc`](agents/rules/ai-metrics.mdc) | One `AIMetrics` entry per **change**, not per edit, appended to a file header rather than replacing existing entries: `timestamp` for a change made in one pass, or `interval` covering it when several edits were made in sequence. Every agent commit message ends with one using `interval`, and so does any GitHub issue, pull request, comment, review or release an agent creates or posts, in a fenced code block. |
| [`unexpected-behaviour.mdc`](agents/rules/unexpected-behaviour.mdc) | Stop and ask before coding around unexpected behaviour from an API, service or component. |
| [`plan-documents.mdc`](agents/rules/plan-documents.mdc) | Plans live in `agents/plans/` as `YYYYMMDD-NN-<kebab-slug>-<id8>.plan.md`, and end with a `## Status` section (`pending`/`in-progress`/`implemented`/`on-hold`/`rejected`, with links) and an `## AIMetrics` section. |

The `name`, `version` and `model` values must describe the agent that actually
did the work in the current session. For DSH that is `@deepseek-ai/dsh`, the
installed version (`dsh --version`), and the `model` from the
`agent-default-model` entry of the active profile
(`$DSH_HOME/profiles/<profile>/cordis.patch.yml`).

Headers are not required on files that are not authored work:

 * **dotfiles** — a file whose name begins with `.`, anywhere in the tree;
 * **lockfiles and machine-generated files** — regenerated by their tool
   rather than written;
 * **`agents/rules/*.mdc`** — rule definitions, which start with YAML
   frontmatter that has to stay the first content in the file.

Each rule file is split into a shared **core** and a project-local part. The
text between `<!-- core:start -->` and `<!-- core:end -->` is kept identical
across Calycopis-broker, Calycopis-openapi and lithosia-quadra. Everything
outside those markers, including the frontmatter and the `<!-- local:start -->`
block, is specific to this project. Do not change the core here on its own —
make the same change in the other two projects.

## API surface

The web-service API (OpenAPI 3.1.0) exposes the following paths. Each endpoint
accepts and returns JSON, XML, and YAML content. Error responses are always RFC
9457 `application/problem+json` problem details documents.

* `POST /requests` - Submit an execution request; either redirects (303) to the created offer-set or returns the `IvoaOfferSetResponse` (200).
* `POST /direct` - Submit a direct execution request that skips the offer process; redirects (303) to the created session or returns an `IvoaAbstractExecutionSession` (200). A rejected request returns `400` `IvoaProblemDetails` with type `urn:ivoa:calycopis:error:execution-rejected` and the failed session's diagnostics in the `messages` extension member.
* `GET /offersets/{uuid}` - Retrieve an offer-set.
* `GET /sessions/{uuid}` - Retrieve an execution session.
* `POST /sessions/{uuid}` - Update an execution session (e.g. change phase via an `IvoaAbstractUpdate`).

## Prerequisites

* **Python 3.9+** with `pyyaml` (for the schema pre-processor) and `yq` (for `bin/versions.sh`)
* **Java 21** (for the Maven-based code generators; CI uses Java 25)
* **Maven** (provided via the `mvnw` wrapper in each codegen project)
* **pip**, **build**, and **twine** (for building the Python package)

## Build process

The build steps are individual scripts in `bin/`. All commands below assume the
working directory is the project root.

### Step 1: Install schema pre-processor dependencies

```
pip install -r isobeon/requirements.txt
```

### Step 2: Configure the versions

`bin/versions.sh` reads `config.yaml` and exports the schema, Java, and Python
package versions as `CALYCOPIS_OPENAPI_*` environment variables:

```
source bin/versions.sh config.yaml
```

With the current `config.yaml` this sets:

* `CALYCOPIS_OPENAPI_SCHEMA_VERSION` - the schema version (`1.0.11`)
* `CALYCOPIS_OPENAPI_SCHEMA_PATH` - the schema path (`v1.0`)
* `CALYCOPIS_OPENAPI_SCHEMA_FILE` - the merged schema filename (`execution-broker-1.0.11.yaml`)
* `CALYCOPIS_OPENAPI_SPRING_VERSION` - the Java package version (`1.0.11-SNAPSHOT`)
* `CALYCOPIS_OPENAPI_PYTHON_VERSION` - the Python package version (`1.0.11.dev0`)

When run inside a GitHub Actions job it also writes these values to `GITHUB_ENV`.

### Step 3: Process the schema

`bin/buildschema.sh` runs the isobeon pre-processor to merge the multi-file
schema into a single YAML file under `/tmp`:

```
bin/buildschema.sh
```

This is equivalent to:

```
python isobeon/schema-processor.py \
    schema/v1.0/execution-broker.yaml \
    /tmp/execution-broker-1.0.11.yaml
```

### Step 4: Build and install the Java Spring server package

`bin/buildjavaspring.sh` builds and installs the `calycopis-openapi-spring` Maven
artifact into the local Maven repository. The Calycopis-broker project depends on
this artifact.

The Maven POM uses the `openapi-generator-maven-plugin` to generate classes from
the processed schema at build time, so Step 3 must be completed first.

```
bin/buildjavaspring.sh
```

This is equivalent to:

```
pushd codegen/java/spring/
./mvnw \
    -Drevision=1.0.11-SNAPSHOT \
    -Dcalycopis.schema.file=/tmp/execution-broker-1.0.11.yaml \
    clean install
popd
```

Generated sources are written to:
`codegen/java/spring/target/generated-sources/openapi/`

### Step 5: Build and install the Java client package

`bin/buildjavaclient.sh` builds and installs the `calycopis-openapi-client` Maven
artifact into the local Maven repository.

```
bin/buildjavaclient.sh
```

This is equivalent to:

```
pushd codegen/java/client/
./mvnw \
    -Drevision=1.0.11-SNAPSHOT \
    -Dcalycopis.schema.file=/tmp/execution-broker-1.0.11.yaml \
    clean install
popd
```

### Step 6: Build the Python client package

`bin/buildpythonclient.sh` uses the Maven `openapi-generator-maven-plugin` to
generate the Python client into `codegen/python/client/target/`, copies the
hand-written wrapper layer into the generated package, and builds it:

```
bin/buildpythonclient.sh
```

This is equivalent to:

```
pushd codegen/python/client/
./mvnw \
    -Drevision=1.0.11.dev0 \
    -Dcalycopis.schema.file=/tmp/execution-broker-1.0.11.yaml \
    clean generate-sources
popd

cp -r codegen/python/client/wrappers \
    codegen/python/client/target/calycopis_openapi_client/wrappers

python -m build codegen/python/client/target
```

The wheel is written to `codegen/python/client/target/dist/`.

### Step 7: Install the Python client locally

To make the generated Python client available in the development environment:

```
pip install codegen/python/client/target/dist/*.whl
```

## Full build sequence

To build everything from scratch:

```
pip install -r isobeon/requirements.txt
source bin/versions.sh config.yaml

bin/buildschema.sh
bin/buildjavaspring.sh
bin/buildjavaclient.sh
bin/buildpythonclient.sh
pip install codegen/python/client/target/dist/*.whl
```

## Version management

All versions are defined explicitly in `config.yaml`:

* `openapi.schema.version` - the OpenAPI schema version (currently `1.0.11`).
* `openapi.spring.version` - the Java Spring and Java client package version (currently `1.0.11-SNAPSHOT`).
* `openapi.python.version` - the Python client package version (currently `1.0.11.dev0`).

`bin/versions.sh config.yaml` reads the file and exports the corresponding
environment variables (`CALYCOPIS_OPENAPI_SCHEMA_VERSION`,
`CALYCOPIS_OPENAPI_SPRING_VERSION`, `CALYCOPIS_OPENAPI_PYTHON_VERSION`), plus the
schema path and combined schema filename (`CALYCOPIS_OPENAPI_SCHEMA_PATH`,
`CALYCOPIS_OPENAPI_SCHEMA_FILE`). The build scripts take their versions from these
variables, so `bin/versions.sh` must be run before any build. When run inside a
GitHub Actions job it also writes the values to `GITHUB_ENV`.

The version is applied to:

* The processed schema output filename (`execution-broker-1.0.11.yaml`)
* The Maven builds via `-Drevision=...` (all three POMs)
* The generated Python package (`packageVersion` in the POM `configOptions`)

## Code generation details

All three targets use the `openapi-generator-maven-plugin` (v7.23.0) embedded in
their Maven POM. Model class names come directly from the schema component names:
most start with `Ivoa` (e.g. `IvoaSimpleComputeResource`), and the pre-existing
`Ivoa*` and `Skao*` data-resource components keep their names. No generator
model-name prefix is configured.

### Java Spring server (`calycopis-openapi-spring`)

* Generator: `openapi-generator-maven-plugin` v7.23.0
* Parent POM: `spring-boot-starter-parent` 4.1.0
* API package: `net.ivoa.calycopis.openapi.spring.api`
* Model package: `net.ivoa.calycopis.openapi.spring.model`
* Uses the `delegatePattern` for Spring controller delegation
* Generates XML support (`withXml`)
* Date mappings: `DateTime` → `java.time.Instant`, `Date` → `java.util.Date`

### Java client (`calycopis-openapi-client`)

* Generator: `openapi-generator-maven-plugin` v7.23.0
* API package: `net.ivoa.calycopis.openapi.client.api`
* Model package: `net.ivoa.calycopis.openapi.client.model`
* Uses the `native` library
* Date mappings: `DateTime` → `java.time.Instant`, `Date` → `java.util.Date`

### Python client (`calycopis_openapi_client`)

* Generator: `openapi-generator-maven-plugin` v7.23.0 (generator `python`)
* Package name: `calycopis_openapi_client`
* Output directory: `codegen/python/client/target/`
* Includes a hand-written wrapper layer at `calycopis_openapi_client/wrappers/`
  providing a higher-level `ExecutionBrokerClient` class for submitting offer-set
  requests, polling session phases, and updating sessions.

## CI/CD

The GitHub Actions workflows in `.github/workflows/`:

* `build-packages.yml` - The main build and publish workflow. Jobs:
  * `build-combined-schema` - Runs the isobeon pre-processor and uploads the merged schema as an artifact.
  * `build-python-client` - Generates and builds the Python wheel; publishes it to the UKSRC Nexus `localpypi` repository on pushes to `main` (when run from the `uksrc/Calycopis-openapi` repository).
  * `build-java-client` - Builds the Java client jar; deploys it to the UKSRC Nexus Maven repository or the IVOA GitHub Packages repository on pushes to `main`.
  * `build-java-spring` - Builds the Java Spring jar; deploys it to the UKSRC Nexus Maven repository or the IVOA GitHub Packages repository on pushes to `main`.
* `test-workflow.yml` - A small workflow used to test environment variable and secret propagation through GitHub Actions steps.
