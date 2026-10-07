# pdfannex-docstore

An optional reference adapter for the example HTTP docstore API, used with
the `pdfannex` LaTeX package. It provides
`\includedoc[options]{id}{title}` for including documents from an HTTP
docstore.

This package does not integrate with a named third-party document-store
product. The service must implement the example API documented in the source
repository. Its included mock server is for demonstrations and tests, not
production use. The package contains the resolver, helper library, companion
LaTeX package and user documentation; the mock server and development tooling
remain in the source repository.

[pdfannex-adapter-template](https://github.com/nocona71/pdfannex-adapter-template),
currently under development, will provide service-neutral scaffolding.
This repository is intended to remain its first complete reference instance,
with the existing `pdfannex-docstore` package name and independent releases.

## Requirements

- `pdfannex` dated 2026/05/01 or later (version 0.2.0 or later).
- `texlua`, provided by TeX Live, to run the resolver.
- `curl` on `PATH` when resolving or checking docstore sources.

The adapter does not access the network during LaTeX compilation. Run
`pdfannex prepare`, `update` or `status` to contact the service. If curl is
missing, the resolver reports that it must be installed and available on
`PATH`. Locked builds use the stored PDF objects and do not require curl or the
resolver.

## Installation and use

Install `pdfannex` and `pdfannex-docstore`. Make sure the TeX distribution makes
the `pdfannex-resolver-docstore` script available on `PATH`; otherwise add its
scripts directory. Install curl separately if it is not already available.

```latex
\usepackage{pdfannex-docstore}
...
\includedoc[label=contract]{contract-42}{Contract}
```

Set `PDFANNEX_DOCSTORE_URL` to the service base URL and, if needed,
`PDFANNEX_DOCSTORE_TOKEN` to a bearer token. The resolver implements
`pdfannex://docstore/<id>[?rev=<n>]`. Without `rev`, it pins the latest
revision during `prepare`.

For the protocol details and test server, see the
[pdfannex-docstore repository](https://github.com/nocona71/pdfannex-docstore).

## License

This package is distributed under the LaTeX Project Public License 1.3c or
later. See `LICENSE`.
