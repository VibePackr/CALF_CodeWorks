# CALF CodeWorks

[English](README.md) | **한국어**

[제품 쇼케이스](https://lab.vibepackr.com/codeworks/) · [VibePackr 플랫폼](https://www.vibepackr.com/) · [라이브 PoC](https://poc.vibepackr.com/) · [사용·설치 가이드](https://www.vibepackr.com/guide/) · [14화 만화 안내](https://www.vibepackr.com/comic/) · [릴리스 (v1.9.35)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.35)

`CALF CodeWorks`는 인터넷이 차단된 **폐쇄망(Air-Gapped) 및 오프라인 개발 환경**을 위해 설계된 순수 Rust 기반 Minimal-TCB 로컬 개발 환경(`calf-codeworks`)과 결정형 거버넌스·확장 샌드박스(`calf-govctl`, `cwext`, `calf-wasm-host`) 워크벤치입니다.

이 GitHub 저장소는 **`CALF CodeWorks`의 공개 플러그인 SDK(`sdk/`)·문서(`docs/`)·오픈소스 고지(`THIRD_PARTY_NOTICES.ko.md`)** 만을 공개하며, 호스트·UI·거버넌스 엔진의 자체 소스코드는 포함하지 않습니다. 컴파일된 실행 바이너리는 **GitHub Releases (`v1.9.35`)** 에서 **macOS (`arm64`)**, **Linux (`x86_64` / `amd64`)**, **Windows (`x86_64`)** 대상으로 **Pure-Rust Minimal-TCB** (`CodeWorks-Local-*` / `codeworks-local_*`)와 **Tauri Desktop** (`CodeWorks-1.9.35-macOS-arm64.dmg`, `CodeWorks-Desktop-*` / `codeworks-desktop_*`) 에디션으로 분리 배포됩니다.

### `v1.9.35` 주요 변경 사항
- **무네트워크 OS 샌드박스 LSP 3.17 시맨틱·리팩터링 엔진 (Phase 1)**: 11개 언어 프로필(`rust`, `go`, `python`, `java`, `csharp`, `c`, `cpp`, `typescript`, `javascript`, `kotlin`, `sql`)의 외부 LSP 서버를 `Zero-Network` OS 샌드박스(`PluginSupervisor`, `O_NOFOLLOW`, SHA-256 바이너리 핀) 안에서 실행합니다. 변경 작업(`rename`, `codeActions`, `preview_workspace_edit`)은 디스크 직접 쓰기 없이(`diskMutations: 0`) 인메모리 Unified Diff와 형식 온톨로지 What-If 영향 분석으로 생성해 `ProposalIntakeQueue`로 전달합니다.
- **Headless 시맨틱 + 형식 온톨로지 CLI (Phase 2)**: `calf-codeworks cli doctor|ontology|semantic|batch`를 추가해 GUI/웹 서버 없이 NDJSON `semantic batch` 세션 재사용, 워밍업 재시도, PowerShell UTF-8 BOM 제거, 읽기 전용 검증(`diskMutations: 0`, `grantsExecutionAuthority: false`)을 수행합니다.
- **다국어 구조 CST 및 LSP→OWL ABox Fusion (Phase 3)**: Go, Java, C#, Kotlin, C/C++, SQL 구조 추출기를 확장하고, OWL 2 RL 추론(25 클래스·13 속성·4 체인·10 공리), 5 SHACL 셰이프, Tarjan SCC 순환 탐지, What-If 시뮬레이션, RDF 내보내기(JSON-LD / Turtle), `ontology fuse`(LSP 호출 계층 융합)를 통합했습니다.
- **3 OS 실호스트 샌드박스 검증**: macOS(`sandbox-exec`: `rust-analyzer` + `clangd`), Linux(`bubblewrap --unshare-net`: `rust-analyzer`), Windows 11 Console Session 1(Win32 AppContainer + Job Object: `rust-analyzer`, verbatim `\\?\` URI 정규화 및 `scratch_dir` 격리)에서 라이브 실행 및 `diskMutations: 0`을 검증했습니다.

---

## 폐쇄망(Air-Gapped) 개발 환경 설계

- **완전 오프라인 실행**: 외부 인터넷·클라우드 API·CDN·서드파티 `npm` 런타임(`0`개)·Node.js·Electron·Tauri·JIT 없이 단일 배포 패키지로 폐쇄망 워크스테이션에 반입·실행할 수 있습니다.
- **폐쇄망 내 AI 추론 선택지**: `Local-LLM` 에디션은 `Gemma 3 1B IT (Q4_0)` `.gguf`와 `calf-infer`를 번들 내 봉인 탑재해 외부 통신 없이 로컬 추론을 수행합니다. `Core` 에디션은 폐쇄망 내부 루프백 추론 서버(`127.0.0.1` / `[::1]` 전용), 로컬 Agent CLI, 또는 CNSA 2.0 하이브리드 서명된 사내 `.gguf` 모델 팩(`--model-dir`) 마운트를 지원합니다.
- **네트워크 격리 및 쓰기 통제**: Tier 3 `LSP`/`MCP`/`DAP` 브리지는 기본 `Zero-Network`(`plugin-zero-net`) OS 샌드박스(macOS `sandbox-exec`, Linux `bwrap --unshare-net`, Windows Win32 AppContainer + Job Object)에서 실행되며, 모든 플러그인·LSP 리팩터링·AI 수정 제안은 디스크 직접 쓰기 없이(`diskMutations: 0`) 호스트 `Diff Proposal Gate`의 사용자 검토를 거칩니다.
- **오프라인 무결성 검증**: 모델 팩과 `.cwext` 플러그인의 CNSA 2.0 하이브리드 서명 검증(`calf-govctl`, `cwext`) 및 배포본 `SHA256SUMS.txt` 검증이 외부 인증 서버 연결 없이 로컬에서 완결됩니다.

---

## 실행 화면 (Live Screenshots)

### 1. 워크벤치 에디터 · 심볼 구조 트리 · Code Assistant
![CALF CodeWorks Main Editor and Code Assistant](docs/screenshots/codeworks-editor.png)
- 좌측 프로젝트 파일 트리 및 심볼 구조(`Structure`), 중앙 Rust 소스 에디터(`src/engine.rs`, 인라인 타입 힌트·미니맵), 우측 `Code Assistant`(`Context Help`, `Local Docs`, `AI Chat`)가 오프라인 결정형 모드로 동작하는 화면입니다.

### 2. 형식 Code Ontology (OWL 2 RL / SHACL) 및 Module Flow
![CALF CodeWorks Code Ontology Graph](docs/screenshots/codeworks-ontology.png)
- 파일·모듈·심볼 간 의존성·호출 관계와 `Formal / What-If` 패널(OWL 2 RL 추론, SHACL 검증, Tarjan SCC 순환 탐지, Module Flow)을 오프라인에서 표시합니다.

### 3. 무네트워크 LSP 시맨틱 조회 및 인메모리 Diff 미리보기
![CALF CodeWorks Semantic LSP and Diff Preview](docs/screenshots/codeworks-semantic-diff.png)
- OS 샌드박스 내 LSP 프로필 상태, SHA-256 바이너리 핀, 그리고 `diskMutations: 0` 기반 인메모리 `rename` Unified Diff 및 온톨로지 What-If 영향 분석 화면입니다.

### 4. 선언형 확장 (Built-in Power Packs) 및 SDK 거버넌스
![CALF CodeWorks Built-in Power Packs](docs/screenshots/codeworks-extensions.png)
- `calf.extension.v1` / `calf.extension.v2` 스키마 기반 선언형 언어·진단 팩과 기능 기반 권한 경계(`Diff Proposal Gate`, Zero-JIT Wasm, OS 샌드박스 브리지)를 제공합니다.

---

## 다운로드 (`v1.9.35` 릴리스 — Minimal-TCB · Tauri Desktop 분리 배포)

모든 배포 패키지, SHA-256/384/512 체크섬, PQC 앵커 `.release-manifest.json`, CycloneDX/SPDX SBOM은 [GitHub Releases (`v1.9.35`)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.35)에서 내려받을 수 있습니다.

### 1) Pure-Rust Minimal-TCB (`Node 0 B` · `Tauri 0 B` · `JIT 0 B`)
Tauri·Node.js·JIT RWX 없이 순수 Rust 호스트(`calf-codeworks`)와 격리 브라우저 셸로 동작하는 Minimal-TCB 에디션입니다. macOS 패키지는 봉인된 `Gemma 3 1B IT (Q4_0)` 가중치·`calf-infer`(서명 후 재해시된 `calf-infer.sha256` 포함)와 `codeworks-minimal-tcb.{cdx,spdx,sbom-manifest}.json`을 함께 제공합니다. Linux/Windows는 경량 `Core` 호스트(`--model-dir`, 루프백 추론, Agent CLI, Tier 3 브리지 연동 가능)로 배포됩니다.

| OS / 아키텍처 | 파일명 | 크기 | SHA-256 | 서명 · 검증 상태 |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-1.9.35-macOS-arm64.dmg` | 884.8 MiB (`927,782,592` B) | `ead4f10b59adbb9fe5ca48fa3e3240450c860c7f5d177524e6e5f4d0c90a0dfe` | Developer ID 서명, Apple 공증·티켓 첨부 (`CodeWorks Local.app`, Gemma 3 1B IT `Q4_0`, PQC 앵커 매니페스트·SBOM) |
| **Linux** (`x86_64`) | `CodeWorks-Local-1.9.35-linux-x86_64.tar.gz` | 26.6 MiB (`27,912,336` B) | `fec1db17b22c371bdeab002308a18130a261b0f47b84f5b5c4ba0f68bcf0d9b8` | Unsigned tarball (PQC 앵커 릴리즈 매니페스트, `bwrap --unshare-net` 검증) |
| **Linux** (`amd64` `.deb`) | `codeworks-local_1.9.35_amd64.deb` | 20.0 MiB (`20,934,706` B) | `88acd80b1d90877e4d716556d7fd792c30deb94848cddc4ed07b31c839747f1f` | Unsigned `.deb` 패키지 |
| **Windows** (`x86_64`) | `CodeWorks-Local-1.9.35-windows-x86_64.zip` | 26.8 MiB (`28,103,103` B) | `f49679c106a5846f707c32122788e8d65b91a13f7f605b4a47f2fe7f085e29dd` | Authenticode unsigned (PQC 앵커 릴리즈 매니페스트, PE W^X & CFG + Win32 AppContainer 런타임 검증) |

### 2) Tauri Desktop (`CodeWorks.app` / `codeworks-desktop` + Pure-Rust 호스트)
네이티브 OS WebView 셸(`calf-codeworks-desktop`, 네이티브 메뉴바 및 업데이트 기능 포함)과 순수 Rust 호스트(`calf-codeworks`)를 결합한 데스크톱 에디션입니다. macOS 패키지는 봉인된 `Gemma 3 1B IT (Q4_0)` 및 `codeworks.{cdx,spdx,sbom-manifest}.json`을 포함합니다.

| OS / 아키텍처 | 파일명 | 크기 | SHA-256 | 서명 · 검증 상태 |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-1.9.35-macOS-arm64.dmg` | 886.2 MiB (`929,196,373` B) | `d5ed4c6fabc30e85c684dc87e6a1a866913f1e15e3fe94d8e265524c69357ee8` | Developer ID 서명, Apple 공증·티켓 첨부 (`CodeWorks.app`, PQC 앵커 매니페스트·SBOM, Gemma 3 1B IT `Q4_0`) |
| **Linux** (`x86_64`) | `CodeWorks-Desktop-1.9.35-linux-x86_64.tar.gz` | 28.6 MiB (`29,961,513` B) | `a87469bdc6643dcd71c6d0426d87ee7225cad896d00c9971ebbf4a390acc3df7` | Unsigned tarball (`WebKit2GTK` + PQC 앵커 릴리즈 매니페스트) |
| **Linux** (`amd64` `.deb`) | `codeworks-desktop_1.9.35_amd64.deb` | 21.4 MiB (`22,462,206` B) | `fcb556ca1cf68d81a05da6e485488d17a249bfae210d19dcc7b56f1dd7663166` | Unsigned `.deb` (`WebKit2GTK` + `xvfb` 스모크 검증) |
| **Windows** (`x86_64`) | `CodeWorks-Desktop-1.9.35-windows-x86_64.zip` | 28.9 MiB (`30,322,967` B) | `1272cc69722a059f3c0398cb984d8d3d7219be5056286b6ac3c7cfd2215a1dd3` | Authenticode unsigned (PQC 앵커 릴리즈 매니페스트, PE W^X & CFG + Win32 AppContainer 런타임 검증) |

무결성 검증:
```sh
shasum -a 256 -c *.sha256
```

---

## Core vs Local-LLM 에디션 및 외부 LLM 연동

| 구분 | `Core` (Vanilla) | `Local-LLM` (Gemma 3 1B IT) |
|---|---|---|
| 런타임 구성 | Node.js `0` B, Tauri `0` B, JIT RWX `0` B | `Core` 구성 + `calf-infer` + `llama.cpp`/`ggml` + Gemma 3 1B IT (`Q4_0`) |
| 모델 무결성 | 미탑재 (외부 `--model-dir` 연결 시 공개키 검증) | 번들 내 `manifest.json` CNSA 2.0 하이브리드 서명 검증 |
| 외부 LLM 연동 | 루프백 HTTP 서버, Agent CLI, Tier 3 MCP+HTTP 브로커, `--model-dir` | 내장 모델 + 모든 외부 LLM 연동 경로 |

`Core` 에디션에서 외부 LLM을 연결하는 4가지 경로(로컬 루프백 서버, 로컬 Agent CLI, Tier 3 MCP+HTTP 브로커, `--model-dir` 사후 탑재)는 [에디션 및 외부 LLM 연동 가이드](docs/EDITIONS_AND_EXTERNAL_LLM_GUIDE.ko.md)에 정리되어 있습니다.

---

## 공개 플러그인 SDK (`calf.extension.v2`)

CodeWorks 플러그인은 권한과 실행 경계에 따라 3개 계층으로 분리되며, 모든 계층에서 **워크스페이스 직접 디스크 쓰기는 차단**되고 호스트의 **Diff Proposal Gate** 검토를 거칩니다.

| 계층 | 실행 경계 | 주요 구성 |
|---|---|---|
| **Tier 1** | 호스트 선언형 레이어 (`0` 코드 실행) | 언어 문법, 스니펫, 정규식 진단 규칙, 명령 템플릿 |
| **Tier 2** | Zone 3 `calf-wasm-host` (Zero-JIT Wasm MVP) | 연료·메모리 제한 Wasm 확장 (`calf:codeworks@1.0.0` WIT 계약) |
| **Tier 3** | OS 샌드박스 자식 프로세스 (`plugin-zero-net`) | `LSP` / `MCP` / `DAP` stdio 브리지 (SHA-256 핀, `O_NOFOLLOW`), 허용 목록 HTTP 브로커 |

### SDK 구성 파일
- 개발자 가이드: [docs/PLUGIN_SDK_GUIDE.ko.md](docs/PLUGIN_SDK_GUIDE.ko.md)
- WIT 인터페이스 계약: [sdk/wit/calf-codeworks-plugin.wit](sdk/wit/calf-codeworks-plugin.wit)
- 매니페스트 JSON 스키마: [sdk/schemas/calf-extension-v2.schema.json](sdk/schemas/calf-extension-v2.schema.json) / [v1 스키마](sdk/schemas/calf-extension-v1.schema.json)
- 매니페스트 예제:
  - [Tier 1 선언형 규칙 예제](sdk/examples/tier1-declarative/manifest.json)
  - [Tier 2 Zero-JIT Wasm 예제](sdk/examples/tier2-wasm/manifest.json)
  - [Tier 3 LSP / MCP 브리지 예제](sdk/examples/tier3-lsp-mcp/manifest.json)

---

## 확장 생태계 지원 계획 및 개발자 참여

### 지속 지원 계획
- **공개 계약 버전 유지**: `calf.extension.v2` JSON 스키마와 `calf:codeworks@1.0.0` WIT 인터페이스의 스키마 안정성과 하위 호환성을 유지하면서 기능을 확장합니다.
- **레퍼런스 예제 및 가이드 확충**: Tier 1(언어·진단 팩), Tier 2(Zero-JIT Wasm 포맷터·정적 분석기), Tier 3(폐쇄망 오프라인 `LSP`/`MCP`/`DAP` 브리지) 레퍼런스 매니페스트와 `cwext` 패키징·서명 가이드를 지속적으로 추가합니다.
- **폐쇄망 배포·서명 워크플로 지원**: 서드파티 카운터서명(`THIRD_PARTY_REGISTRY_COUNTERSIGNED`)과 사내 폐쇄망 신뢰 루트(`ENTERPRISE_CUSTOMER_ROOT`) 기반 `.cwext` 검증·배포 절차를 지속 지원합니다.

### 개발자 참여 방법
- **Pull Request**: `sdk/examples/` 하위 신규 확장 매니페스트 예제 추가, 스키마 검증 보완, SDK 문서 개선에 기여할 수 있습니다(공개 SDK 저장소 기여분에는 `MIT OR Apache-2.0` 라이선스가 적용됩니다).
- **Issues (`https://github.com/VibePackr/CALF_CodeWorks/issues`)**: 필요한 `host-workspace` / `host-ui` / `host-http` WIT 인터페이스, 신규 언어·디버거·MCP 브리지 요구사항, 폐쇄망 환경 호환성 이슈를 제보해 주시기 바랍니다.
- **확장 및 폐쇄망 운용 사례 공유**: 자체 제작한 `.cwext` 매니페스트 예제나 폐쇄망 운용 구성을 공유하면 SDK 호환성 검증과 공식 레퍼런스 문서에 반영할 수 있습니다.

---

## 보안 · 암호 · 컴플라이언스 상태

- **제로 Node / 제로 JIT 구조**: 호스트(`calf-codeworks`), 거버넌스 CLI(`calf-govctl`, `cwext`), Wasm 인터프리터(`calf-wasm-host`) 모두 순수 Rust 정적 바이너리이며 서드파티 `npm` 런타임 의존성은 `0`개입니다.
- **메모리 실행 보호 (`W^X`)**: macOS Hardened Runtime(`allow-jit` 미부여), Linux `GNU_STACK RW` 확인, Windows PE W^X 및 Control Flow Guard(`/guard:cf`)가 적용됩니다.
- **PQC 및 인증 표기 범위**: 하이브리드 서명 및 키 교환(`ML-DSA-87 + Ed25519`, `ML-KEM-1024 + X25519`)은 일반 기업 및 비NSS(OMB M-26-15 위험평가 전환 경로) 기준의 알고리즘 정합 구현입니다. 현재 `fips_140_3_validated` 상태는 `false`이며, 이는 제3자 `FIPS 140-3` CMVP 모듈 인증 또는 국가안보시스템(NSS) `CNSA 2.0` 승인과 동일하지 않습니다(향후 검증 모듈 교체 경계: `CryptoProvider`).

---

## 라이선스 및 오픈소스 고지

- **본 저장소의 공개 SDK 자료**(`sdk/`, `docs/`, 매니페스트 예제): `MIT OR Apache-2.0` 라이선스로 공개됩니다([LICENSE](LICENSE)).
- **GitHub Releases 배포 바이너리**(`Core` / `Local-LLM` 실행 패키지): 상용·독점 바이너리 배포본이며, 호스트 및 UI 자체 소스코드는 본 저장소에 포함되지 않습니다.
- **서드파티 오픈소스 및 모델 약관 고지**: 배포 바이너리에 링크된 오픈소스 크레이트(`ring`, `fips203`, `fips204`, `serde` 등), `llama.cpp`/`ggml` (`MIT`), 그리고 `Local-LLM` 에디션의 Google **Gemma Terms of Use** 고지는 [THIRD_PARTY_NOTICES.ko.md](THIRD_PARTY_NOTICES.ko.md)에서 확인할 수 있습니다.
