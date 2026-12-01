# prereleases — the L4 binary shelf

Standalone `l4` and `jl4-lsp` binaries, built from
[`legalese/l4-ide`](https://github.com/legalese/l4-ide)'s long-lived
integration branch `unstable` and published to **this repo's**
[Releases page](https://github.com/legalese/prereleases/releases).

**This is not the stable line and carries no compatibility promise.** Stable
builds are the VS Code extensions released from `l4-ide`'s `main` under
`l4-ide-build-<n>` tags.

## Why a separate repo

Releases and tags are repo-scoped, so prerelease archives cut from `unstable`
would otherwise land on `l4-ide`'s releases page beside the stable extension
builds — a surface its maintainers keep for the stable track (the one
prerelease published there, `unstable-20260805-c873bb5`, was deleted within
days). This repo is the shelf: its releases page and tag namespace exist for
nothing else, and `l4-ide` carries no trace — no workflow runs, no tags, no
releases.

## Getting a build

Tags are `unstable-<YYYYMMDD>-<short-sha>`; the SHA names the `l4-ide` commit
the archive was built from. Each release carries one archive per platform
(`linux-x64`, `darwin-arm64`, `win32-x64`) plus `SHA256SUMS`; each archive
extracts to a directory of its own name holding `l4`, `jl4-lsp`, a
`libraries/` copy of the L4 standard library, and `BUILD-INFO.txt`. The
release body carries copy-paste download instructions.

### The WebAssembly build

Each release also carries the L4 core compiled to WebAssembly, built from the
same `l4-ide` commit as the archives: `jl4-core.wasm`, `jl4-core.mjs` (its
JavaScript glue) and `wasm-version.txt` (`<YYYYMMDD>-<first 8 of the commit>`),
under the names `l4-ide`'s `main-tag.yml` gives them on its releases. Their
SHA-256 lines are in a separate asset, `SHA256SUMS-wasm`, in the same format as
`SHA256SUMS`: check them with `sha256sum --ignore-missing -c SHA256SUMS-wasm`
(`shasum -a 256 --ignore-missing -c SHA256SUMS-wasm` on a Mac without
coreutils). `SHA256SUMS` lists the archives only and is never changed after the
release is published.

They arrive **after** the archives: the workflow publishes the binaries first
and attaches the WebAssembly when its own job finishes, so a failed or slow
WebAssembly build never holds the binaries back. A release page opened in
that window has the archives and no `jl4-core.*` yet. The WebAssembly is an
optional extra, so if its build or attach fails the run is still green, because
the binaries are out. The failure is not silent: the release body says so under
"WASM: not attached", with the result of each step and a link to the run, and
the run's summary and a warning annotation on it say the same. Treat any
`jl4-core.*` asset on such a release as unverified unless `SHA256SUMS-wasm`
lists it. "Re-run failed jobs" on that run repairs the release: the four WASM
assets are replaced, never added twice, and so is the WASM section of the body.
That section sits between `<!-- wasm-status -->` and `<!-- /wasm-status -->`
(invisible in the page); a re-run replaces what is between them and nothing
else, so text added to the body by hand, before or after, survives. Only a
complete section (a begin marker and the next end marker) is ever replaced; a
begin marker with no end marker is treated as ordinary text and left alone, and
a new section is added at the end, so nothing is ever deleted from a marker to
the end of the body. A marker line inside a fenced code block of hand-written
text is skipped as far as a line-by-line reading can tell; if it misreads (a
fence of four backticks around three, say), the worst outcome is one extra
section at the end or, if a complete example section (begin marker, text, end
marker) sits inside a misread fence, that example's text being replaced; the
loss stops at the example's own end marker. Releases cut before the WebAssembly
build was added carry no `jl4-core.*` at all.

Known limits:

- The run stays open, and so holds the `unstable-prerelease` concurrency group,
  until the WebAssembly jobs end. Every step that can hang has its own timeout
  (toolchain install 20 minutes, build 55), so a hang ends as a failed step; the
  job limits (90 and 30 minutes) are a backstop, and the worst case, about 120
  minutes, would delay the next cut. What the run's conclusion is after a
  JOB-level timeout has not been measured, which is why the step timeouts exist.
- The toolchain is installed by a pinned `ghc-wasm-meta` commit, checked
  against a sha256, and that commit is part of the toolchain's cache key, so
  changing the pin starts from a fresh toolchain. But that commit's `setup.sh`
  still downloads the GHC and other bindists its `autogen.json` names, by dated
  URL: `autogen.json` carries a sha256 for each, which `setup.sh` does not check,
  so those downloads are pinned by URL and not by hash. A cold shelf run can
  therefore build with a different GHC build than the one `l4-ide`'s CI has
  cached: 9.10.3.20260403 in a recent `l4-ide` log, 9.10.3.20260731 from a
  bootstrap of the pinned commit on 2026-12-01.
- The caches are saved by hand: the toolchain once it has installed and passed
  its check, the dependencies after the build whether or not it succeeded, so a
  cold run that fails does not leave every later run cold. A build that failed
  is saved under a prefix of its own, `wasm-partial-`, with the day of the run;
  it is listed after the finished entries in `restore-keys`, so a finished entry
  always wins, it is only used by a later run on the same UTC day, and a build
  that started from any restored entry saves no partial. A save that fails or times
  out does not stop the WebAssembly from being built and attached.

## Cutting a build

`.github/workflows/prerelease.yml`, dispatched by hand (Actions → Run
workflow, or `gh workflow run prerelease.yml --repo legalese/prereleases`).
`dry_run` defaults to **true** — a full rehearsal that builds, smoke-tests
and checksums everything, WebAssembly included (its load test too), but
creates no tag and no release. Uncheck it to publish. Publishing is an
outward-facing act; a human decides when.

The WebAssembly job keeps its toolchain and dependencies in this repo's Actions
cache, which no other repo's cache can fill. The first run after the cache is
empty (or after seven days without a run, when GitHub evicts it) installs the
toolchain and builds every dependency from nothing, and takes much longer than
the archives do. With warm caches, `l4-ide`'s own CI runs the same steps in 4 to
7 minutes.

## Using a shelf build in VS Code's L4 extension

The extension and this shelf serve different goals — the extension bundles
whatever `l4`/`jl4-lsp` shipped with its own stable release, and a shelf
build lets you run the editor against a specific `unstable` commit instead
(a fix that hasn't reached a stable extension release yet, or a bisection).
Two binaries, two separate steps — the extension has no single "use this
build" switch.

**`jl4-lsp` (language features — diagnostics, hover, go to definition, etc.):**

1. Download and extract the archive for your platform (see "Getting a
   build" above), e.g. to `~/l4-builds/l4-unstable-20261001-abc1234-darwin-arm64/`.
2. macOS only: clear the quarantine attribute before VS Code (or anything
   else) will run it —
   `xattr -dr com.apple.quarantine ~/l4-builds/l4-unstable-20261001-abc1234-darwin-arm64`.
3. In VS Code, open Settings (`Cmd+,` / `Ctrl+,`), search for
   `jl4.serverExecutablePath`, and set it to the full path of the extracted
   `jl4-lsp` binary — e.g.
   `/Users/you/l4-builds/l4-unstable-20261001-abc1234-darwin-arm64/jl4-lsp`
   (`jl4-lsp.exe` on Windows). Equivalently, in `settings.json`:

   ```json
   "jl4.serverExecutablePath": "/Users/you/l4-builds/l4-unstable-20261001-abc1234-darwin-arm64/jl4-lsp"
   ```

4. Run **Developer: Reload Window** (or restart VS Code). The extension's
   Output panel (the "L4" channel) logs
   `[client] Using configured server path: ...` on connect, confirming it
   picked up the shelf build rather than its own bundled binary or whatever
   `jl4-lsp` is on `PATH` — that's the extension's full resolution order, in
   that priority.
5. To go back to the extension's own bundled binary, clear the setting
   (empty string) and reload again.

**`l4` (the standalone CLI — `l4 check`, `l4 export`, `l4 batch`, etc.):**

The extension's **L4: Install L4 CLI** command (`l4.installCli`) only installs
the binary bundled *inside the extension*; there's no setting that points it
at an external build. To use the shelf's `l4` instead, put it on your `PATH`
yourself, ahead of (or in place of) anything `l4.installCli` already
installed — e.g. on macOS/Linux:

```bash
ln -sf ~/l4-builds/l4-unstable-20261001-abc1234-darwin-arm64/l4 ~/.local/bin/l4
```

(That's the same location `l4.installCli` uses, so this simply overwrites
its symlink.) Confirm with `l4 --help` in a fresh terminal — `BUILD-INFO.txt`
inside the extracted archive records the exact commit it was built from.
