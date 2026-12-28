# pdfannex-docstore: reference HTTP docstore adapter for pdfannex

A complete, self-contained example of a pdfannex source adapter (Resolver
Protocol 1), originally developed inside the
[`nocona71/pdfannex`](https://github.com/nocona71/pdfannex) monorepo as
`adapter-example/` and extracted to this standalone repository (see that
repo's [ADR 0017](https://github.com/nocona71/pdfannex/blob/main/docs/decisions/0017-adapter-ci-composite-action.md)).
This repository remains a complete, runnable reference adapter for the example
HTTP API described below. It does not integrate with a named third-party
document-store product. `docstore_server.py` is a mock service for demonstrations
and tests, not a production document server.

> Status: CTAN ready, but not available on CTAN yet (neither is `pdfannex`).
> Install both from their GitHub releases as described under
> [Use it with pdfannex](#use-it-with-pdfannex).

[pdfannex-adapter-template](https://github.com/nocona71/pdfannex-adapter-template),
currently under development, will provide service-neutral
scaffolding for creating, testing, packaging and releasing new adapters.
Docstore is intended to be its first concrete instance and reference
implementation; it will retain its resolver, mock service, fixtures, package
identity and independent releases. It will not be emptied or renamed, and
creating the template does not require recreating docstore as a GitHub fork.

The resolver needs `texlua` (TeX Live) and `curl`. Python 3 is needed only for
the mock server and tests. `pdfannex-docstore.sty` declares a version
dependency on `pdfannex`, resolved by the user's TeX installation — this repo
otherwise has no build-time dependency on the core package. Integration/e2e
tests use a pinned released core package, not a source checkout (see below).

| File | Purpose |
|---|---|
| `pdfannex-resolver-docstore` | The adapter: a texlua executable speaking Protocol 1 on stdin/stdout |
| `adapter-lib.lua` | Minimal JSON, file and SHA-256 helpers (copy along) |
| `docstore_server.py` | Mock document service (HTTP) with fault injection, for tests and demos |
| `conformance.py` | Generic protocol conformance check for any resolver |
| `test_docstore.py` | Module tests of the adapter alone (`make test`) |
| `test_integration.py` | Plain files and docstore documents in one document, using the pinned released pdfannex package and CLI |
| `core_dependency.py` | Core release pin, SHA-256 verification, download cache and CTAN-to-TDS layout |
| `test_package.py` | CTAN/TDS archive checks and isolated TDS/CTAN install locked-build tests (`make test-fast`) |
| `e2e_ctan.py` | End-to-end install test for the released core and built adapter CTAN archives |
| `release_tds_latexmk_e2e.py` | Manual smoke test of released core + adapter TDS artifacts with a first-build `latexmk` run |
| `build.lua`, `ctan/` | Standalone `l3build` configuration and user-facing package docs |
| `pdfannex-docstore.sty` | Optional companion package; requires pdfannex dated 2026/05/01 or later |
| `.github/actions/test/action.yml` | Composite test action invoked by this repo's own CI |
| `.github/workflows/ci.yml` | CI: unit tests, packaging, and combined install/e2e tests against the pinned core release |
| `.github/workflows/release-please.yml`, `ctan-release.yml` | Independent versioning and CTAN/TDS release, mirroring the core repository |

The composite action runs `make test` against **pdfannex-v0.10.0**. The release
tag, CTAN asset name and SHA-256 checksum are pinned in `core_dependency.py`;
update all three together when upgrading the test dependency. No core checkout
or `PDFANNEX_HOME` is needed. Anyone invoking the action elsewhere must install
the test tools listed in the workflow.

Run the focused package tests with `make test-fast`; they always check adapter
archives when `l3build` is available. With the required TeX/curl tools, they
download and verify the pinned core CTAN release and check isolated
TDS and CTAN installations, resolver selection and a locked rebuild. The
release is cached under `build/dependencies/`; the first run needs public GitHub
access, but subsequent runs use the verified cache. Download or checksum errors
fail the tests rather than silently skipping them. The helper maps the released
CTAN files into a TDS archive without compiling core source. `make core-dependency` prefetches the dependency.
The devcontainer's `make test-fast` startup check uses the same release and runs
the full installed-package tests. CI additionally has a
fresh-container TeX Live package-manager test: it installs only the adapter
from a local repository, confirms `tlmgr` installs the declared core dependency,
then tests both local and docstore PDFs through a locked rebuild.

Build the separate CTAN/TDS package with `make package`. The CTAN archive is
`pdfannex-docstore-ctan.zip`; the TDS archive is
`build/distrib/tds/pdfannex-docstore.tds.zip`. The package contains the
companion `.sty`, resolver, helper library, README, license, PDF manual and a
resolver man page.

## Example HTTP API

The resolver expects the following example API. A service must implement this
API to work with this adapter; arbitrary document-store APIs are not supported.
The included mock service implements it for demonstrations and tests.

`pdfannex://docstore/<id>[?rev=<n>]` from an HTTP document service:

```text
GET /docs/<id>            -> {"id": "<id>", "latest": <n>}
GET /docs/<id>/<n>.pdf    -> PDF bytes          (Authorization: Bearer <token>)
```

Configuration comes from the environment: `PDFANNEX_DOCSTORE_URL` (required),
`PDFANNEX_DOCSTORE_TOKEN` (optional) and `PDFANNEX_DOCSTORE_TIMEOUT` (seconds,
default 30). The token is handed to curl through a private temporary config
file, so it never appears in the process list. HTTP errors map to protocol
errors: 401 `authentication-required`, 403 `permission-denied`, 404
`resource-not-found`, anything else `temporarily-unavailable`.
If curl is missing, the resolver returns `temporarily-unavailable` with an
install/PATH hint; `describe` itself does not require curl.

Try it: `python3 docstore_server.py ROOT --token SECRET` serves
`ROOT/<id>/<n>.pdf`; then export the two variables above.

| Aspect | Where to look |
|---|---|
| Source options (`?rev=`) and `unsupported-source-option` | `parse_source` |
| Pinning a floating request to a concrete revision | `resolve_one` (`resolved`) |
| Update and tamper detection | `status_one` |
| Refusing non-PDF content | `remote_revision` |
| Configuration, curl call, error mapping | `fetch` |
| Protocol plumbing: `describe`, errors, protocol version | bottom of the file |

## Use it with pdfannex

1. Install the core and this adapter into your TeX Live user tree (`TEXMFHOME`,
   no `sudo`):

   ```bash
   curl -fsSL https://github.com/nocona71/pdfannex/releases/latest/download/install-latest.sh | bash
   curl -fsSL https://github.com/nocona71/pdfannex-docstore/releases/latest/download/install-latest.sh | bash
   ```

   Run the same commands again to upgrade. Each script first checks that
   everything it needs is installed and asks for confirmation. A first
   installation prints "no recorded installation", which is expected. To try
   the adapter from a checkout instead, put `pdfannex-resolver-docstore` and
   `adapter-lib.lua` in one directory on `PATH`.
2. In the document, write the URI or define a command:

   ```latex
   \usepackage{pdfannex}
   \NewAnnexSource{\includedoc}{docstore}   % or \usepackage{pdfannex-docstore}
   ...
   \includedoc[label=contract]{contract-42}{Contract}
   \includeannex{pdfannex://docstore/contract-42?rev=2}{Contract, rev. 2}
   ```

3. Set `PDFANNEX_DOCSTORE_URL` and, if needed, `PDFANNEX_DOCSTORE_TOKEN` as
   described above. Then run:

   ```bash
   pdfannex init                # once per project
   latexmk -pdf document.tex    # downloads and locks the PDFs, then builds
   ```

   With `pdfannex` 0.10.0 or later, `init` also creates the `.latexmkrc` that
   lets `latexmk` prepare the sources; see the
   [latexmk integration guide](https://github.com/nocona71/pdfannex/blob/main/docs/latexmk-integration.md).
   Without `latexmk`, build once, run `pdfannex prepare document.tex` and
   build again.
   `pdfannex status document.tex` reports `update-available` when a newer
   revision appears; `pdfannex update document.tex` accepts it.

The package needs no knowledge of the adapter: any scheme name works with
`\NewAnnexSource`. Adapters are arbitrary code, so the CLI runs them from
`prepare`, `update` and `status`, never while compiling. Secrets belong in the
environment, never in the lock, the requests file or the document.

## Reference for adapter developers

[pdfannex-adapter-template](https://github.com/nocona71/pdfannex-adapter-template)
will be the starting point for new adapters. While its scaffolding is under
development, this implementation can be studied as a working
example, not as service-neutral scaffolding:

1. Inspect `pdfannex-resolver-docstore` for source parsing, service calls and
   protocol plumbing. A new adapter supplies its own scheme and service behavior.
2. Use `test_docstore.py` as a reference for service-specific tests. They cover what an adapter must get
   right before any integration test: invalid sources and options, a deleted
   document, server outages, bad credentials, redirects, timeouts, tampered content, garbage metadata, batches
   with mixed results and malformed requests. Hash checking against the lock
   is the pdfannex CLI's job, not the adapter's.
3. Check protocol conformance of any resolver:

   ```bash
   cd project && python3 /path/to/conformance.py \
     /path/to/pdfannex-resolver-SCHEME SCHEME pdfannex://SCHEME/good pdfannex://SCHEME/missing
   ```

Resolve artifacts are temporary files (`/tmp/lua_*`) that the CLI moves into its
store. Behaviour worth keeping: downloads must start with `%PDF-`; `status`
reports `update-available` when a newer revision exists or when the locked
revision's bytes changed, and an error when it was deleted.

## Manual release sanity check

To install this repository's and pdfannex's released TDS artifacts into a
real TeX Live user tree and build a combined document by hand, see
[`docs/manual-native-texlive-sanity-check.md`](docs/manual-native-texlive-sanity-check.md).
