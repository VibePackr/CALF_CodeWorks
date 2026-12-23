# CALF CodeWorks

**English** | [한국어](README.ko.md)

[Product Showcase](https://lab.vibepackr.com/codeworks/) · [VibePackr Platform](https://www.vibepackr.com/) · [Live PoC](https://poc.vibepackr.com/) · [Usage & Install Guide](https://www.vibepackr.com/guide/) · [14-Episode Comic](https://www.vibepackr.com/comic/) · [Releases (v1.9.35)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.35)

`CALF CodeWorks` is a pure-Rust Minimal-TCB local development environment (`calf-codeworks`) paired with a deterministic governance and extension sandbox (`calf-govctl`, `cwext`, `calf-wasm-host`), built for **air-gapped and offline development environments**.

This repository publishes only the **public Plugin SDK (`sdk/`), documentation (`docs/`), and open-source notices (`THIRD_PARTY_NOTICES.md`)** for `CALF CodeWorks`. Proprietary host, UI, and governance engine source code is not included in this repository. Prebuilt binaries are distributed via **GitHub Releases (`v1.9.35`)** in two clearly separated editions across **macOS (`arm64`)**, **Linux (`x86_64` / `amd64`)**, and **Windows (`x86_64`)**: **Pure-Rust Minimal-TCB** (`CodeWorks-Local-*` / `codeworks-local_*`) and **Tauri Desktop** (`CodeWorks-1.9.35-macOS-arm64.dmg`, `CodeWorks-Desktop-*` / `codeworks-desktop_*`).

### What's New in `v1.9.35`
- **Zero-Network OS-Sandboxed LSP 3.17 Semantic & Refactoring Engine (Phase 1)**: Connects language servers across 11 language profiles (`rust`, `go`, `python`, `java`, `csharp`, `c`, `cpp`, `typescript`, `javascript`, `kotlin`, `sql`) inside the OS-sandboxed `Zero-Network` `PluginSupervisor` (`O_NOFOLLOW`, SHA-256 binary pinning). Mutating operations (`rename`, `codeActions`, `preview_workspace_edit`) produce in-memory unified diffs paired with formal ontology What-If checks (`diskMutations: 0`) and hand off proposals to `ProposalIntakeQueue`.
- **Headless Semantic + Formal Ontology CLI (Phase 2)**: Added `calf-codeworks cli doctor|ontology|semantic|batch` with NDJSON `semantic batch` session reuse, warmup retries, PowerShell UTF-8 BOM handling, and read-only enforcement (`diskMutations: 0`, `grantsExecutionAuthority: false`).
- **Multi-Language Structural CST & LSP-to-OWL ABox Fusion (Phase 3)**: Extended structural extraction for Go, Java, C#, Kotlin, C/C++, and SQL; integrated OWL 2 RL reasoning (25 classes, 13 properties, 4 property chains, 10 axioms), 5 SHACL shapes, Tarjan SCC cycle detection, What-If simulation, RDF export (JSON-LD / Turtle), and `ontology fuse` (LSP call hierarchy fused into the formal ontology).
- **3-OS Live Sandbox Verification**: Verified Zero-Network LSP execution and `ontology fuse` (`diskMutations: 0`) on macOS (`sandbox-exec`: `rust-analyzer` + `clangd`), Linux (`bubblewrap --unshare-net`: `rust-analyzer`), and Windows 11 Console Session 1 (Win32 AppContainer + Job Object: `rust-analyzer` with verbatim `\\?\` URI normalization and `scratch_dir` confinement).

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

## Downloads (`v1.9.35` Release — Separated Minimal-TCB & Tauri Desktop)

All release archives, SHA-256/384/512 checksums, PQC-anchored `.release-manifest.json` files, and CycloneDX/SPDX SBOMs are distributed on [GitHub Releases (`v1.9.35`)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.35).

### 1) Pure-Rust Minimal-TCB (`Node 0 B` · `Tauri 0 B` · `JIT 0 B`)
Zero-Tauri pure-Rust host (`calf-codeworks`), zero Node.js, zero JIT RWX. Uses an isolated ephemeral browser shell on macOS/Linux/Windows. macOS includes sealed `Gemma 3 1B IT (Q4_0)` weights + `calf-infer` (regenerated post-sign `calf-infer.sha256`), accompanied by `codeworks-minimal-tcb.{cdx,spdx,sbom-manifest}.json`. Linux and Windows ship the lightweight `Core` host (`--model-dir` / loopback / Agent CLI / Tier 3 bridge compatible).

| OS / Architecture | File | Size | SHA-256 | Signing & Verification Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-1.9.35-macOS-arm64.dmg` | 884.8 MiB (`927,782,592` B) | `ead4f10b59adbb9fe5ca48fa3e3240450c860c7f5d177524e6e5f4d0c90a0dfe` | Developer ID signed, Apple notarized & stapled (`CodeWorks Local.app`, Gemma 3 1B IT `Q4_0`, PQC-anchored manifest & SBOM) |
| **Linux** (`x86_64`) | `CodeWorks-Local-1.9.35-linux-x86_64.tar.gz` | 26.6 MiB (`27,912,336` B) | `fec1db17b22c371bdeab002308a18130a261b0f47b84f5b5c4ba0f68bcf0d9b8` | Unsigned tarball (PQC-anchored release manifest, `bwrap --unshare-net` verified) |
| **Linux** (`amd64` `.deb`) | `codeworks-local_1.9.35_amd64.deb` | 20.0 MiB (`20,934,706` B) | `88acd80b1d90877e4d716556d7fd792c30deb94848cddc4ed07b31c839747f1f` | Unsigned `.deb` package |
| **Windows** (`x86_64`) | `CodeWorks-Local-1.9.35-windows-x86_64.zip` | 26.8 MiB (`28,103,103` B) | `f49679c106a5846f707c32122788e8d65b91a13f7f605b4a47f2fe7f085e29dd` | Authenticode unsigned (PQC-anchored release manifest, PE W^X & CFG + Win32 AppContainer runtime verified) |

### 2) Tauri Desktop (`CodeWorks.app` / `codeworks-desktop` + Pure-Rust Host)
Native OS webview application shell (`calf-codeworks-desktop`, native menubar integration, macOS signed-DMG updater) paired with the pure-Rust host (`calf-codeworks`). macOS includes sealed `Gemma 3 1B IT (Q4_0)` weights + `calf-infer`, accompanied by `codeworks.{cdx,spdx,sbom-manifest}.json`.

| OS / Architecture | File | Size | SHA-256 | Signing & Verification Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-1.9.35-macOS-arm64.dmg` | 886.2 MiB (`929,196,373` B) | `d5ed4c6fabc30e85c684dc87e6a1a866913f1e15e3fe94d8e265524c69357ee8` | Developer ID signed, Apple notarized & stapled (`CodeWorks.app`, PQC-anchored manifest & SBOM, Gemma 3 1B IT `Q4_0`) |
| **Linux** (`x86_64`) | `CodeWorks-Desktop-1.9.35-linux-x86_64.tar.gz` | 28.6 MiB (`29,961,513` B) | `a87469bdc6643dcd71c6d0426d87ee7225cad896d00c9971ebbf4a390acc3df7` | Unsigned tarball (`WebKit2GTK` + PQC-anchored release manifest) |
| **Linux** (`amd64` `.deb`) | `codeworks-desktop_1.9.35_amd64.deb` | 21.4 MiB (`22,462,206` B) | `fcb556ca1cf68d81a05da6e485488d17a249bfae210d19dcc7b56f1dd7663166` | Unsigned `.deb` (`WebKit2GTK` + `xvfb` smoke tested) |
| **Windows** (`x86_64`) | `CodeWorks-Desktop-1.9.35-windows-x86_64.zip` | 28.9 MiB (`30,322,967` B) | `1272cc69722a059f3c0398cb984d8d3d7219be5056286b6ac3c7cfd2215a1dd3` | Authenticode unsigned (PQC-anchored release manifest, PE W^X & CFG + Win32 AppContainer runtime verified) |

Integrity check:
```sh
shasum -a 256 -c *.sha256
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
