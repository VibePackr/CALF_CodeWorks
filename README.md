# CALF CodeWorks

**English** | [한국어](README.ko.md)

[Product Showcase](https://lab.vibepackr.com/codeworks/) · [VibePackr Platform](https://www.vibepackr.com/) · [Live PoC](https://poc.vibepackr.com/) · [Usage & Install Guide](https://www.vibepackr.com/guide/) · [14-Episode Comic](https://www.vibepackr.com/comic/) · [Releases (v1.9.36)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.36)

`CALF CodeWorks` is a pure-Rust Minimal-TCB local development environment (`calf-codeworks`) paired with a deterministic governance and extension sandbox (`calf-govctl`, `cwext`, `calf-wasm-host`), built for **air-gapped and offline development environments**.

This repository publishes only the **public Plugin SDK (`sdk/`), documentation (`docs/`), and open-source notices (`THIRD_PARTY_NOTICES.md`)** for `CALF CodeWorks`. Proprietary host, UI, and governance engine source code is not included in this repository. Prebuilt binaries are distributed via **GitHub Releases (`v1.9.36`)** in two clearly separated editions across **macOS (`arm64`)**, **Linux (`x86_64` / `amd64`)**, and **Windows (`x86_64`)**: **Pure-Rust Minimal-TCB** (`CodeWorks-Local-*` / `codeworks-local_*`) and **Tauri Desktop** (`CodeWorks-Desktop-*` / `codeworks-desktop_*`).

### What's New in `v1.9.36`
- **Governed CoW VFS Shadow Agent (`diskMutations: 0`)**: Executes patch generation and verification inside an in-memory Copy-on-Write shadow workspace before disk writes require approval. Adds SSE streaming, mid-run cancel/steer, 2-strike identical-failure stall detection (`StallTracker`), Deep Tier auto-escalation, deterministic boundary fuzzing, execution-based `spec_verify`, temperature-diversified Best-of-N (up to 4 samples), experience-ledger Few-Shot RAG, `<<<FILE:` recovery, `granite4:micro` default non-China model compliance policy, Git worktree parallel session queue, and atomic multi-file transactions.
- **Zero-Net Built-in Semantic Engine & Low-Latency FIM/NEP**: Provides go-to-definition, references, hover, import/export diagnostics, Quick-Fix, and multi-file `rename` (in-memory unified diff + ontology What-If) from the built-in `RepoIndexStore` without requiring external LSP servers, paired with native Ollama FIM streaming, `llama-server /infill` sidecar management, speculative prefix caching, Next Edit Prediction (NEP), incremental AST indexing, local vector cache, and the `esbuild` web build pipeline (`2.45 MB` / `2.5 MB` budget).
- **Air-Gap Private GPU/LoRA Binding & `CALF Efficiency`**: Adds runtime/CLI/UI binding for internal RFC1918 OpenAI-compatible/Ollama GPU servers and verified `.gguf` LoRA adapters (`O_NOFOLLOW`, non-exec bit, GGUF magic, SHA-256) with offline LoRA training recipe emission, embedded `CALF Efficiency` (`light`/`strict` risk classification, affected test routing, failure compression, secret redaction, read-only `CALF/Harness` detection), central policy engine, hash-chained SIEM JSONL audit logs, and SSH stdio v2 remote RPC.
- **3-OS CI, Signing & Release (`51` Assets)**: Passed Rust `290/290` + integration `6/6`, JS `125/125` + signing `6/6`, hygiene (`block: 0 / warn: 0`), `bench-coding-20` mock `20/20`, and 3-OS native CI (`macos-15`, `ubuntu-24.04`, `windows-2022`). macOS `arm64` `Local` and `Desktop` DMGs are Developer ID signed, Apple notarized & stapled; Linux and Windows archives carry RSA-4096 GPG detached signatures (`.asc` / `.zip.asc`) and `EXTERNALLY_ANCHORED` PQC manifests.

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

## Downloads (`v1.9.36` Release — Separated Minimal-TCB & Tauri Desktop)

All release archives, SHA-256/384/512 checksums, RSA-4096 GPG detached signatures (`.asc` / `.zip.asc`), PQC-anchored `.release-manifest.json` files, `SHA256SUMS.txt`, and CycloneDX/SPDX SBOM (`292` components) are distributed on [GitHub Releases (`v1.9.36`)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.36).

### 1) Pure-Rust Minimal-TCB (`Node 0 B` · `Tauri 0 B` · `JIT 0 B`)
Zero-Tauri pure-Rust host (`calf-codeworks`), zero Node.js, zero JIT RWX. Uses an isolated ephemeral browser shell on macOS/Linux/Windows. `v1.9.36` packages ship the lightweight `Core` edition (model-free; connect local Ollama `granite4:micro`, `llama-server /infill`, internal RFC1918 GPU servers, Agent CLIs, or signed `--model-dir` packs).

| OS / Architecture | File | Size | SHA-256 | Signing & Verification Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-1.9.36-macos-arm64.dmg` | 28.7 MiB (`30,103,469` B) | `7141a240fc4a72af3dade81f04474f704118b6f0c2f283c38baa285cb90d0c48` | Developer ID signed, Apple notarized & stapled (`core` Minimal-TCB, zero JIT entitlements, SBOM `292` components) |
| **Linux** (`x86_64`) | `CodeWorks-Local-1.9.36-linux-x86_64.tar.gz` | 27.5 MiB (`28,797,642` B) | `d6b5dd7f7a82f69d536abe765c30f247f4fd259898dbb12899bb304bcfc62365` | ELF W^X hardened, RSA-4096 GPG detached `.asc`, `EXTERNALLY_ANCHORED` PQC manifest |
| **Linux** (`amd64` `.deb`) | `codeworks-local_1.9.36_amd64.deb` | 20.6 MiB (`21,646,080` B) | `418ddc46ab9e8ce6ed89995082e93a844f10ee8c576f39a0ede7a6ef6345ccca` | RSA-4096 GPG detached `.asc` |
| **Windows** (`x86_64`) | `CodeWorks-Local-1.9.36-windows-x86_64.zip` | 27.7 MiB (`29,054,344` B) | `b2476320372f78960b764e08160f52501716d3ba7f141152a424070d108ae517` | PE32+ W^X/CFG, runtime verified, RSA-4096 GPG `.zip.asc`, `EXTERNALLY_ANCHORED` manifest (`authenticode_signed: false`) |

### 2) Tauri Desktop (`CodeWorks Desktop.app` / `codeworks-desktop` + Pure-Rust Host)
Native OS webview application shell (`calf-codeworks-desktop`, native menubar integration) paired with the pure-Rust host (`calf-codeworks`) in `core` edition (model-free; connect local Ollama `granite4:micro`, `llama-server /infill`, internal RFC1918 GPU servers, Agent CLIs, or signed `--model-dir` packs).

| OS / Architecture | File | Size | SHA-256 | Signing & Verification Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Desktop-1.9.36-macos-arm64.dmg` | 32.3 MiB (`33,819,881` B) | `be2c998a25d9d05018eab4730fa5e4dd56b9827575058edbfcb4c1e9679987ee` | Developer ID signed, Apple notarized & stapled (`CodeWorks Desktop.app`, `EXTERNALLY_ANCHORED` manifest, smoke exit `0`) |
| **Linux** (`x86_64`) | `CodeWorks-Desktop-1.9.36-linux-x86_64.tar.gz` | 29.4 MiB (`30,838,020` B) | `4bb90c1aef5b9d9d55aae3e9466918a7d4fe03076b566f798a883cc3b328e852` | `WebKit2GTK`, RSA-4096 GPG detached `.asc`, `EXTERNALLY_ANCHORED` PQC manifest |
| **Linux** (`amd64` `.deb`) | `codeworks-desktop_1.9.36_amd64.deb` | 22.1 MiB (`23,134,828` B) | `3c047656c06c06939387575ea3ad99642b61e33abe6985e37fc40bdd5119d358` | `WebKit2GTK`, RSA-4096 GPG detached `.asc` |
| **Windows** (`x86_64`) | `CodeWorks-Desktop-1.9.36-windows-x86_64.zip` | 29.8 MiB (`31,270,324` B) | `93f162daaa674d718a8792f4f1b44afa5c350bbf8f07a9eb1b3689f7e9a13990` | PE32+ W^X/CFG, runtime verified, RSA-4096 GPG `.zip.asc`, `EXTERNALLY_ANCHORED` manifest (`authenticode_signed: false`) |

Integrity check (GPG key fingerprint `ACA5F7AA0AE883F659BA9F54F5E7BE4876AA2A15`):
```sh
shasum -a 256 -c SHA256SUMS.txt
gpg --import *-gpg-pubkey.asc
gpg --verify CodeWorks-Local-1.9.36-linux-x86_64.tar.gz.asc CodeWorks-Local-1.9.36-linux-x86_64.tar.gz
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
