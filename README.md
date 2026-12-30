<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="ascension-map-visualizer by AI Ascension" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**AI Ascension** · [All repositories](https://github.com/AI-Ascension) · [Docs](docs/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-dark.svg">
  <img alt="AI-Ascension — Inspect how AI requests to a game get fenced, one Rust contract at a time. Bounded runtime host trace confirmed. Deterministic tests: confirmed." src="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

# Ascension Map Visualizer

## About

Ascension Map Visualizer validates and presents player-visible Slay the Spire 2 map bundles. It provides an offline-capable browser viewer and a deterministic Rust renderer that writes SVG and PNG images. The game mod supplies permitted topology and current legal bindings; the harness supplies analysis and recorded decision context. Analysis policy stays in the harness: this tool does not estimate rewards or future legality.

**Implementation is in progress.** The offline product has passing synthetic tests. Complete native host/provider integration, final companion pins, independent review, and platform packaging have separate acceptance gates in [implementation status](docs/IMPLEMENTATION_STATUS.md). No release or deployed gameplay compatibility is implied.

The supported architecture is game host → game mod → gateway → MCP → harness → bundle/feed → visualizer. The visualizer cannot contact the game or grant authority from a stored action ID. The protocol is consumed from its exact Git revision in `Cargo.toml` and `Cargo.lock`. Harness schemas are inert copied contracts under `contract-artifacts/`. See [ownership and rollout](docs/decisions/0001-ownership-and-additive-map-capability.md), [operations](docs/OPERATIONS.md), [privacy](SECURITY.md), and [acceptance tracking](docs/acceptance.json).

## Install

Build with the Rust toolchain pinned in `rust-toolchain.toml` (1.97.1). The first source build needs access to the pinned dependencies.

```sh
cargo build --release --locked --package map-visualizer
```

The executable is `target/release/map-visualizer` on Linux and `target\release\map-visualizer.exe` on Windows. The release executable embeds its demo and browser assets; it needs no game files, credentials, provider calls, or observability service.

## Quick Start

Generate and serve the embedded synthetic map:

```sh
./target/release/map-visualizer demo --out ./map-demo --serve
```

The command prints a viewer URL on `127.0.0.1`. Open it, and press Ctrl-C to stop the server.

The output directory must not already exist. It contains the validated bundle, `overview.svg`, `overview.png`, `viewer.json`, and an offline browser app (`index.html`). For fully offline inspection, open `index.html` and select `viewer.json` with the file picker. Bundle-provided SVG and HTML are never executed by the server.

## Usage

The examples below run the built executable as `map-visualizer`.

```sh
map-visualizer doctor
map-visualizer validate --bundle ./map-demo
map-visualizer render --bundle ./input-bundle --out ./new-render --width 2400 --height 3600
map-visualizer serve --bundle ./map-demo --port 18791
map-visualizer serve --root ./harness-artifacts --port 18791
map-visualizer replay --root ./harness-artifacts --port 18791
```

`doctor` reports the native platform, contract identities, renderer versions, limits, and capabilities. `validate` checks strict JSON, protocol and harness schemas, lineage, digests, viewer correspondence, and exact image reproduction for this renderer. `render` atomically publishes a new directory and refuses to replace an existing one. Standalone bundles and replay frames are historical and never dispatchable.

`serve --root` follows the harness's bounded `feed.json`; `replay --root` loads historical frames without polling. Feed bundles live in directories named by their bundle digest. The default port is `0`, which selects an available loopback port. Listeners bind only to `127.0.0.1`. No command accepts a public bind address, remote artifact URL, game credentials, or a gameplay action.

Exit codes are `0` for success, `2` for invalid arguments, `3` for a rejected artifact, and `4` for I/O, rendering, or server failure. `help` prints the complete flag grammar. Rendered image dimensions must be 320–8192 pixels wide and 320–16384 pixels high, with no more than 33,554,432 pixels. Limits are checked before allocation.

The browser supports fit-all, zoom and pan, keyboard inspection, canonical and display ID search, node and edge details, route comparison, visible overlay controls, and historical frame navigation. The whole graph stays present when routes are highlighted. Annotations never dispatch actions.

Aliases identify presentation nodes and keep the canonical mapping. Current, legal, visited, unreachable, unknown, stale, and incomplete states use labels and shapes as well as color. Layout follows logical floor and lane positions, with deterministic disambiguation for duplicate coordinates. Dense maps may need higher resolution and interactive detail inspection. Readability warnings never authorize cropping the graph.

See [browser controls](docs/BROWSER.md) and the [viewer payload contract](docs/VIEWER_PAYLOAD.md).

The browser can also run as a static page on loopback:

```text
python3 -m http.server 4173 --bind 127.0.0.1 --directory web
```

Open `http://127.0.0.1:4173/index.html`. The hosted view requests `GET /api/current`, `GET /api/replay`, and `GET /api/frame/{safe bundle id}` from its own origin. A server without those routes leaves the viewer visible and marks the source disconnected.

For an offline artifact, open `web/index.html` directly. Choose a generated `viewer.json` with **Open artifact**, or load the bundled synthetic example. Imported paths are never fetched. The embedded example is synthetic and has no game connection.

## Configuration

| Variable | Use |
| --- | --- |
| `ASCENSION_MAP_OTLP_PORT` | Optional port for a loopback OpenTelemetry collector. When set, `validate`, `render`, and `demo` attempt to export telemetry. Invalid or unavailable ports disable telemetry. |

Telemetry is optional; no observability service is required. Other runtime settings are command-line flags shown by `map-visualizer help`.

## Development

Run formatting, lint, Rust tests, dependency checks, browser tests, and packaging with:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-targets --all-features --locked
cargo deny check
npm ci --ignore-scripts
npx --no-install playwright install chromium
npm run test:browser
node tools/build-release.mjs
node tools/package.mjs /tmp/map-distribution
```

Choose a new output path appropriate for the operating system. Packaging supports native Linux x86-64 and Windows x86-64/MSVC. It includes dependency notices and checksums, and it creates a `.tar.gz` beside the distribution directory. Extract the archive to preserve Linux executable permissions. `build.json` records the native target, source commit, and dirty-worktree flag.

CI builds and tests on both native platforms and retains build artifacts. It does not publish a release.

Packaging rebuilds with [Rust source-path remapping](https://doc.rust-lang.org/rustc/remap-source-paths.html) and scans every distributed file for local home, source, cache, toolchain, and target prefixes in UTF-8 and UTF-16. A plain local `cargo build` is suitable for development. Use the packaging command for a shareable archive. The release helper preserves environment-supplied compiler flags and adds distribution remapping rules without changing Cargo configuration files.

The browser suite uses the locked development dependency and runs with:

```text
npm ci --no-audit --no-fund
npm run test:browser
```

It covers file loading, hostile-label rendering, fit and zoom, search, pointer and keyboard inspection, overlay preservation, candidate and replay state, fixed-route live loading, and desktop and mobile layouts. Playwright writes reports and screenshots under ignored `artifacts/` paths. No external network or provider call is needed. The generated-artifact integration check is separate; see [browser checks](docs/BROWSER.md) for its inputs and command.

## License

This project is licensed under the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md) for dependency notices. All symbols and glyphs are original project assets.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
