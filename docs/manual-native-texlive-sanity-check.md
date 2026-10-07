# Manual native TeX Live sanity check

Use the TDS release artifacts to install the core package and this docstore
adapter into your host TeX Live user's tree, then compile a custom document.
This is a persistent, unprivileged user-tree install, unlike `texlive_e2e.py`,
which uses an isolated temporary tree.

The artifacts are TDS ZIPs, not TeX Live package-manager containers. The
installer beside each ZIP writes into `TEXMFHOME`, records the installed paths,
and runs `mktexlsr`. It refuses to overwrite files already in the user tree.
If you previously extracted a TDS ZIP manually, remove or back up those old
package files first, or test in a clean separate user tree; the installer
cannot safely claim files that it did not install.

## Download the TDS artifacts

The core dependency is pinned to `pdfannex-v0.5.1`. This release supplies a
CTAN archive, not a separate TDS artifact. From this repository checkout,
use the checksum-verifying helper to assemble a TDS layout from the released
files. This adapter's own artifacts are attached to a release of this
repository; `gh` resolves "latest" automatically when no tag is given.

```bash
mkdir -p /tmp/pdfannex-artifacts/core /tmp/pdfannex-artifacts/docstore
make core-dependency
python3 - <<'PY'
import shutil
from core_dependency import TDS_ARCHIVE
shutil.copy2(TDS_ARCHIVE, "/tmp/pdfannex-artifacts/core/pdfannex.tds.zip")
shutil.copy2("scripts/install-texmfhome-tds.sh", "/tmp/pdfannex-artifacts/core/")
PY
gh release download --repo nocona71/pdfannex-docstore \
  --pattern '*.tds.zip' --pattern 'install-texmfhome-tds.sh' \
  --dir /tmp/pdfannex-artifacts/docstore
```

## Automated clean-tree first-build test

To test the released core and docstore TDS ZIPs without touching your normal
TeX tree, run this from the repository checkout:

```bash
python3 release_tds_latexmk_e2e.py [--adapter-tag TAG]
```

The script uses the verified pinned core release and downloads the adapter's
TDS artifact and installer with `gh` (defaulting to its latest release), then
creates a temporary `HOME` and `TEXMFHOME`. It confirms pdfannex is not visible
before installation, installs the core with this repository's TDS installer
and the adapter with its companion script, and checks
that TeX resolves both packages from the temporary tree. It also creates a
fresh combined showcase project, generates local PDF fixtures, and starts an
in-process docstore mock serving `memo`.

The test uses a project-local `.latexmkrc` with `build/` as the output
directory. It runs only the initial `latexmk -lualatex` build — no manual
`pdfannex init` or `pdfannex prepare` — then checks that the lock and
resolution map were created, latexmk reran after resolution, the PDF contains
both local and docstore annexes with converged references, and `pdfannex
verify` passes. The temporary tree and mock server are removed when the
script exits.

Requirements are `gh` configured to download adapter releases, Python 3, and a
native TeX Live installation providing `kpsewhich`, `mktexlsr`, `pdflatex`,
LuaLaTeX, latexmk, `pdftotext`, `curl`, and `texlua`. This tests TDS
installation into a clean user tree; it does not install a second TeX Live
distribution or use `tlmgr`.

## Install and uninstall

Install both TDS archives without `sudo`:

```bash
CORE="/tmp/pdfannex-artifacts/core"
DOCSTORE="/tmp/pdfannex-artifacts/docstore"
bash "$CORE/install-texmfhome-tds.sh" install "$CORE"/pdfannex.tds.zip
bash "$DOCSTORE/install-texmfhome-tds.sh" install "$DOCSTORE"/pdfannex-docstore.tds.zip
kpsewhich pdfannex.sty
kpsewhich pdfannex-docstore.sty
kpsewhich -format=texmfscripts pdfannex_latexmkrc
```

The script defaults to the `TEXMFHOME` reported by `kpsewhich`. To use a
different user tree, pass it as the third argument to `install`. To remove the
packages later, use the matching script and archive name:

```bash
bash "$DOCSTORE/install-texmfhome-tds.sh" uninstall "$DOCSTORE"/pdfannex-docstore.tds.zip
bash "$CORE/install-texmfhome-tds.sh" uninstall "$CORE"/pdfannex.tds.zip
```

Uninstall removes only paths recorded for that archive; unrelated files and
non-empty directories are left in place. Uninstall the adapter before the core
package when removing both.

## Build a custom document

Keep the mock server running and export the same service configuration in the
shell that runs `latexmk`:

```bash
export PDFANNEX_DOCSTORE_URL=http://127.0.0.1:8080
export PDFANNEX_DOCSTORE_TOKEN=test-token
```

Enable the optional project-local latexmk integration as described in
[pdfannex's latexmk integration guide](https://github.com/nocona71/pdfannex/blob/main/docs/latexmk-integration.md).
Then run the normal single command:

```bash
latexmk -lualatex showcase.tex
```

The first run initializes the lock, resolves the local and docstore PDFs after
the discovery pass, and reruns LuaLaTeX until references converge. A
subsequent locked build uses the stored artifacts without contacting the
server. This repository's [README](../README.md) documents the mock server
layout and resolver setup.
