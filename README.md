# CALF CodeWorks

**English** | [한국어](README.ko.md)

[Product Showcase](https://lab.vibepackr.com/codeworks/) · [VibePackr Platform](https://www.vibepackr.com/) · [Live PoC](https://poc.vibepackr.com/) · [Usage & Install Guide](https://www.vibepackr.com/guide/) · [14-Episode Comic](https://www.vibepackr.com/comic/) · [Releases (v1.9.37)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.37)

`CALF CodeWorks` is a pure-Rust Minimal-TCB local development environment (`calf-codeworks`) paired with a deterministic governance and extension sandbox (`calf-govctl`, `cwext`, `calf-wasm-host`), built for **air-gapped and offline development environments**.

This repository publishes only the **public Plugin SDK (`sdk/`), documentation (`docs/`), and open-source notices (`THIRD_PARTY_NOTICES.md`)** for `CALF CodeWorks`. Proprietary host, UI, and governance engine source code is not included in this repository. Prebuilt binaries are distributed via **GitHub Releases (`v1.9.37`)** in two clearly separated editions across **macOS (`arm64`)**, **Linux (`x86_64` / `amd64`)**, and **Windows (`x86_64`)**: **Pure-Rust Minimal-TCB** (`CodeWorks-Local-*` / `codeworks-local_*`) and **Tauri Desktop** (`CodeWorks-Desktop-*` / `codeworks-desktop_*`).

### What's New in `v1.9.37`
- **Tiered Local Inference (`calf-infer.v3`) & Hardware Fit UI**: Adds tiered MoE routing, 1-Pass shared-prefix multi-token `score_choices`, OS kernel readahead (`posix_madvise` / `PrefetchVirtualMemory`), Hardware Fit summary inside AI Connection settings, and localhost IPv6-to-IPv4 safe-address fallback.
- **Pure-Rust Native AI Verification (No Bundled `calf` Core Required)**: Enables `--edition core` (`Minimal-TCB` and `Tauri Desktop`) to verify and persist AI connections atomically (`ai-connection-state.json`, mode `0600`) across local loopback LLM servers, private RFC1918 LLM gateways, and local CLIs (`agy`/`codex`/`claude` with SHA-256 pinning and 5s `--version` probe). Direct OpenAI HTTPS API returns `501` without bundled `calf` core.
- **Compact Multi-Band Radial Ontology View**: Replaces single-ring radius expansion on high-fanout graphs with dynamic concentric multi-band sector packing (Ramanujan ellipse perimeter capacity + descending degree ordering) and dense edge decluttering (`data-radial-dense="true"`, background edges `opacity: 0.08`, focus edges `0.44`, hover `0.9`).
- **macOS App Icon Bundling & Pre-Release Fixes**: Bundles `CodeWorksLocal.icns` from repository `desktop/icons/icon.icns` during `--edition core` staging and incorporates 15 pre-release deep review fixes.
- **Verification & Release (`42` Assets)**: Rust `workbench-host` `315/315` + `native_ai_connect` `3/3`, JS `115/115`, `eval-logic-harness` `40/40`, `bench-codeworks` `PASS` (`2,468,697 B / 2,500,000 B`), hygiene (`block: 0 / warn: 0`), live Headless Chrome CDP check (`POST /api/workbench/ai` HTTP `200`, 165-node radial view `rings: 8`, `scale: 0.45`). macOS `arm64` `Local` and `Desktop` DMGs are Developer ID signed, Apple notarized & stapled, and `EXTERNALLY_ANCHORED`; Linux and Windows archives are local offline W^X/CFG builds (`gpg_signed: false`, `authenticode_signed: false`, `windows_runtime_verified: false`).

---

## Air-Gapped Development Environment Design

- **Full Offline Execution**: Runs on air-gapped workstations from a single self-contained archive with no external internet access, cloud APIs, CDNs, third-party `npm` runtime dependencies (`0`), Node.js, Electron, Tauri, or JIT execution.
- **Offline AI Inference Options**: The `Local-LLM` edition bundles sealed `Gemma 3 1B IT (Q4_0)` `.gguf` weights and `calf-infer` for local inference without outbound traffic. The `Core` edition supports loopback inference servers (`127.0.0.1` / `[::1]` only), local Agent CLIs, and post-install mounting of CNSA 2.0 hybrid-signed internal `.gguf` model packs (`--model-dir`).
- **Network Isolation & Write Control**: Tier 3 `LSP`/`MCP`/`DAP` bridges run inside the default `Zero-Network` (`plugin-zero-net`) OS sandbox (macOS `sandbox-exec`, Linux `bwrap --unshare-net`, Windows Win32 AppContainer + Job Object). No plugin, LSP refactoring, or AI suggestion can write directly to workspace files; edits pass through the host `Diff Proposal Gate` (`diskMutations: 0`) for explicit user review.
- **Offline Integrity Verification**: CNSA 2.0 hybrid signature verification for model packs and `.cwext` plugins (`calf-govctl`, `cwext`) and archive `SHA256SUMS.txt` checks complete locally without online certificate authorities.

---

## Live Screenshots

### 1. Workbench Editor, Symbol Structure, and Code Assistant
![CALF CodeWorks Main Editor and Code Assistant](docs/screenshots/codeworks-editor.png)
- Integrates the workspace file tree and `Structure` symbol outline on the left, source editor (`src/engine.rs`) with inline type hints and minimap in the center, and `Code Assistant` (`Context Help`, `Local Docs`, `AI Chat`) on the right in offline deterministic mode.

### 2. Formal Code Ontology (OWL 2 RL / SHACL) & Module Flow
![CALF CodeWorks Code Ontology Graph](docs/screenshots/codeworks-ontology.png)
- Renders an offline static and fused dependency graph across files, modules, and symbols alongside the `Formal / What-If` panel (OWL 2 RL reasoning, SHACL shapes, Tarjan SCC cycle detection, and Module Flow).

### 3. Zero-Network LSP Semantic Query & In-Memory Diff Preview
![CALF CodeWorks Semantic LSP and Diff Preview](docs/screenshots/codeworks-semantic-diff.png)
- Displays live OS-sandboxed LSP profile status, SHA-256 binary pinning, and in-memory `rename` unified diff previews paired with ontology What-If checks (`diskMutations: 0`).

### 4. Declarative Extensions (Built-in Power Packs) & SDK Governance
![CALF CodeWorks Built-in Power Packs](docs/screenshots/codeworks-extensions.png)
- Displays `calf.extension.v1` / `calf.extension.v2` declarative language and diagnostic packs alongside capability boundaries (`Diff Proposal Gate`, Zero-JIT Wasm, OS-sandboxed bridges).

---

## Downloads (`v1.9.37` Release — Separated Minimal-TCB & Tauri Desktop)

All `42` release artifacts (`8` archives, SHA-256/384/512 checksums, `.release-manifest.json` files, `SHA256SUMS.txt`, and CycloneDX/SPDX SBOM for `292` components) are distributed on [GitHub Releases (`v1.9.37`)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.37).

### 1) Pure-Rust Minimal-TCB (`Node 0 B` · `Tauri 0 B` · `JIT 0 B`)
Zero-Tauri pure-Rust host (`calf-codeworks`), zero Node.js, zero JIT RWX. Uses an isolated ephemeral browser shell on macOS/Linux/Windows. `v1.9.37` packages ship the lightweight `Core` edition (model-free; connect local Ollama `granite4:micro`, `llama-server /infill`, internal RFC1918 GPU servers, Agent CLIs, or signed `--model-dir` packs).

| OS / Architecture | File | Size | SHA-256 | Signing & Verification Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-1.9.37-macos-arm64.dmg` | 30.3 MiB (`31,754,308` B) | `b04ce7c563dad8cab81cdfb2628dc1799d2a3571149546c22a5fc29435f04696` | Developer ID signed, Apple notarized & stapled, `CodeWorksLocal.icns` bundled, `EXTERNALLY_ANCHORED` manifest |
| **Linux** (`x86_64`) | `CodeWorks-Local-1.9.37-linux-x86_64.tar.gz` | 27.7 MiB (`29,021,726` B) | `d4bc604577092a328e0b180e1a0d1e2c5b11383df47d420e0aae790c66b52d21` | ELF W^X hardened (`gnu_stack_rwe_count: 0`), local offline build, `gpg_signed: false`, `LOCAL_HASH_CHAIN_ONLY` |
| **Linux** (`amd64` `.deb`) | `codeworks-local_1.9.37_amd64.deb` | 19.3 MiB (`20,282,992` B) | `e8b79249c2be873e39273e90791810dd85c64f37a58cc57d697277351b46cb15` | ELF W^X hardened, local offline build, `gpg_signed: false` |
| **Windows** (`x86_64`) | `CodeWorks-Local-1.9.37-windows-x86_64.zip` | 28.0 MiB (`29,315,483` B) | `d7d084622d4a384af4271232c62913d24ed9183ac6c861d0bd8cfc19407b24cb` | PE32+ W^X/CFG hardened, local cross-build (`cargo xwin`), `authenticode_signed: false`, `gpg_signed: false`, `windows_runtime_verified: false` |

### 2) Tauri Desktop (`CodeWorks Desktop.app` / `codeworks-desktop` + Pure-Rust Host)
Native OS webview application shell (`calf-codeworks-desktop`, native menubar integration) paired with the pure-Rust host (`calf-codeworks`) in `core` edition (model-free; connect local Ollama `granite4:micro`, `llama-server /infill`, internal RFC1918 GPU servers, Agent CLIs, or signed `--model-dir` packs).

| OS / Architecture | File | Size | SHA-256 | Signing & Verification Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Desktop-1.9.37-macos-arm64.dmg` | 32.4 MiB (`33,954,354` B) | `10388e8b648e46b5b34e92c2be70d99f3681f53e3be4eb8a76115b60d5f9dcf8` | Developer ID signed, Apple notarized & stapled, `CodeWorksLocal.icns` bundled, `EXTERNALLY_ANCHORED` manifest |
| **Linux** (`x86_64`) | `CodeWorks-Desktop-1.9.37-linux-x86_64.tar.gz` | 29.6 MiB (`31,081,028` B) | `846a8f596b97b8199a123b87e391da664c6cf582cb241086e75b6449c5ceaaf1` | `WebKit2GTK`, ELF W^X hardened, local offline build, `gpg_signed: false`, `LOCAL_HASH_CHAIN_ONLY` |
| **Linux** (`amd64` `.deb`) | `codeworks-desktop_1.9.37_amd64.deb` | 20.7 MiB (`21,719,420` B) | `c7046d8b53947c35663933f356fa4564f8e80d608648c1eb805b82194070ef470` | `WebKit2GTK`, ELF W^X hardened, local offline build, `gpg_signed: false` |
| **Windows** (`x86_64`) | `CodeWorks-Desktop-1.9.37-windows-x86_64.zip` | 30.1 MiB (`31,528,510` B) | `cb934374ed9715516265318689d0e58d1b3a5fe50dec4114cd056de05b2bf207` | PE32+ W^X/CFG hardened, local cross-build (`cargo xwin`), `authenticode_signed: false`, `gpg_signed: false`, `windows_runtime_verified: false` |

Integrity check:
```sh
shasum -a 256 -c SHA256SUMS.txt
```

---

## Core vs Local-LLM Editions & External LLM Integration

| Aspect | `Core` (Vanilla) | `Local-LLM` (Gemma 3 1B IT) |
|---|---|---|
| Runtime Footprint | Node.js `0` B, Tauri `0` B, JIT RWX `0` B | `Core` runtime + `calf-infer` + `llama.cpp`/`ggml` + Gemma 3 1B IT (`Q4_0`) |
| Model Integrity | Not bundled (verifies public key when `--model-dir` is attached) | Bundled `manifest.json` with CNSA 2.0 hybrid signature verification |
| External LLM Integration | Loopback HTTP servers, Agent CLIs, Tier 3 MCP+HTTP broker, `--model-dir` | Embedded model + all external LLM integration paths |

The four official integration paths for attaching external LLMs or custom `.gguf` packs to the `Core` edition are documented in [Editions and External LLM Integration Guide](docs/EDITIONS_AND_EXTERNAL_LLM_GUIDE.md).

---

## Public Plugin SDK (`calf.extension.v2`)

CodeWorks isolates extensions across three tiers according to privilege and execution boundary. Direct workspace disk writes are blocked across all tiers, and proposed changes require user approval through the host **Diff Proposal Gate**.

| Tier | Execution Boundary | Scope |
|---|---|---|
| **Tier 1** | Host Declarative Layer (`0` code execution) | Language grammars, snippets, regex diagnostics, command templates |
| **Tier 2** | Zone 3 `calf-wasm-host` (Zero-JIT Wasm MVP) | Fuel- and memory-bounded Wasm modules (`calf:codeworks@1.0.0` WIT contract) |
| **Tier 3** | OS-Sandboxed Child Process (`plugin-zero-net`) | `LSP` / `MCP` / `DAP` stdio bridges (SHA-256 pinned, `O_NOFOLLOW`), allowlisted HTTP broker |

### SDK Files
- Developer Guide: [docs/PLUGIN_SDK_GUIDE.md](docs/PLUGIN_SDK_GUIDE.md)
- WIT Interface Contract: [sdk/wit/calf-codeworks-plugin.wit](sdk/wit/calf-codeworks-plugin.wit)
- Manifest JSON Schemas: [sdk/schemas/calf-extension-v2.schema.json](sdk/schemas/calf-extension-v2.schema.json) / [v1 schema](sdk/schemas/calf-extension-v1.schema.json)
- Reference Manifest Examples:
  - [Tier 1 Declarative Example](sdk/examples/tier1-declarative/manifest.json)
  - [Tier 2 Zero-JIT Wasm Example](sdk/examples/tier2-wasm/manifest.json)
  - [Tier 3 LSP / MCP Bridge Example](sdk/examples/tier3-lsp-mcp/manifest.json)

---

## Extension Ecosystem Support Plan & Participation

### Ongoing Support Plan
- **Stable Public Contracts**: Maintain schema compatibility for `calf.extension.v2` JSON manifests and the `calf:codeworks@1.0.0` WIT interface across feature additions.
- **Expanded Reference Examples & Tooling Guides**: Continuously publish Tier 1 (language and diagnostic packs), Tier 2 (Zero-JIT Wasm formatters and static analyzers), Tier 3 (air-gapped offline `LSP`/`MCP`/`DAP` bridges), and `cwext` packaging/signing guides.
- **Air-Gapped Distribution & Trust Workflows**: Maintain offline `.cwext` packaging, signing, and CRL verification workflows for both `THIRD_PARTY_REGISTRY_COUNTERSIGNED` and `ENTERPRISE_CUSTOMER_ROOT` trust scopes.

### How Developers Can Participate
- **Pull Requests**: Contribute new extension manifest examples under `sdk/examples/`, schema validation improvements, or SDK documentation updates (contributions to this public SDK repository are licensed under `MIT OR Apache-2.0`).
- **Issues (`https://github.com/VibePackr/CALF_CodeWorks/issues`)**: Request additional `host-workspace` / `host-ui` / `host-http` WIT surfaces, report language/debugger/MCP bridge requirements, or raise air-gapped compatibility issues.
- **Share Extension & Air-Gapped Patterns**: Submit `.cwext` manifest templates or offline toolchain setups for inclusion in compatibility validation and official SDK documentation.

---

## Security, Cryptography & Compliance Status

- **Zero Node / Zero JIT**: The host (`calf-codeworks`), governance CLIs (`calf-govctl`, `cwext`), and Wasm interpreter (`calf-wasm-host`) are compiled pure-Rust static binaries with `0` third-party `npm` runtime dependencies.
- **Memory Execution Protection (`W^X`)**: macOS Hardened Runtime (without `allow-jit`), Linux `GNU_STACK RW` verification, and Windows PE W^X with Control Flow Guard (`/guard:cf`) are enforced.
- **PQC & Certification Scope**: Hybrid signing and key encapsulation (`ML-DSA-87 + Ed25519`, `ML-KEM-1024 + X25519`) follow algorithm-aligned specifications for general enterprise and non-NSS transition paths (OMB M-26-15 risk-assessed migration scope). Current `fips_140_3_validated` status is `false`, and this alignment is not equivalent to third-party `FIPS 140-3` CMVP module validation or National Security Systems (NSS) `CNSA 2.0` approval (modular boundary reserved at `CryptoProvider`).

---

## License & Open-Source Notices

- **Public SDK Materials in This Repository** (`sdk/`, `docs/`, manifest examples): Dual-licensed under `MIT OR Apache-2.0` ([LICENSE](LICENSE)).
- **GitHub Releases Prebuilt Binaries** (`Core` / `Local-LLM` packages): Proprietary binary distributions; proprietary host and UI source code is not included in this repository.
- **Third-Party Open-Source & Model Notices**: Static Rust crate attributions (`ring`, `fips203`, `fips204`, `serde`, etc.), `llama.cpp`/`ggml` (`MIT`), and Google **Gemma Terms of Use** for `Local-LLM` are detailed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
