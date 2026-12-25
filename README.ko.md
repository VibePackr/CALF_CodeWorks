# CALF CodeWorks

[English](README.md) | **한국어**

[제품 쇼케이스](https://lab.vibepackr.com/codeworks/) · [VibePackr 플랫폼](https://www.vibepackr.com/) · [라이브 PoC](https://poc.vibepackr.com/) · [사용·설치 가이드](https://www.vibepackr.com/guide/) · [14화 만화 안내](https://www.vibepackr.com/comic/) · [릴리스 (v1.9.36)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.36)

`CALF CodeWorks`는 인터넷이 차단된 **폐쇄망(Air-Gapped) 및 오프라인 개발 환경**을 위해 설계된 순수 Rust 기반 Minimal-TCB 로컬 개발 환경(`calf-codeworks`)과 결정형 거버넌스·확장 샌드박스(`calf-govctl`, `cwext`, `calf-wasm-host`) 워크벤치입니다.

이 GitHub 저장소는 **`CALF CodeWorks`의 공개 플러그인 SDK(`sdk/`)·문서(`docs/`)·오픈소스 고지(`THIRD_PARTY_NOTICES.ko.md`)** 만을 공개하며, 호스트·UI·거버넌스 엔진의 자체 소스코드는 포함하지 않습니다. 컴파일된 실행 바이너리는 **GitHub Releases (`v1.9.36`)** 에서 **macOS (`arm64`)**, **Linux (`x86_64` / `amd64`)**, **Windows (`x86_64`)** 대상으로 **Pure-Rust Minimal-TCB** (`CodeWorks-Local-*` / `codeworks-local_*`)와 **Tauri Desktop** (`CodeWorks-Desktop-*` / `codeworks-desktop_*`) 에디션으로 분리 배포됩니다.

### `v1.9.36` 주요 변경 사항
- **거버넌스 기반 CoW VFS 섀도 에이전트 (`diskMutations: 0`)**: 모든 패치 생성과 테스트 검증을 메모리 CoW 섀도 워크스페이스에서 수행해 승인 전 디스크 변경을 차단합니다. SSE 실시간 스트리밍, 실행 중 취소/방향 수정(cancel/steer), 2회 동일 실패 스톨 감지(`StallTracker`), 상위 모델(Deep Tier) 자동 승격, 결정론적 경계값 퍼징, `spec_verify`, 온도 다양화 Best-of-N(최대 4샘플), 경험 원장 Few-Shot RAG, `<<<FILE:` 헤더 복구, `granite4:micro` 기본 비중국 모델 컴플라이언스 정책, Git worktree 병렬 세션 큐, 다중 파일 원자적 트랜잭션을 포함합니다.
- **Zero-Net 내장 시맨틱 엔진 & 저지연 FIM/NEP**: 외부 LSP 없이 내장 `RepoIndexStore`만으로 정의 이동, 참조 검색, 호버, import/export 진단, Quick-Fix, 다중 파일 Rename(인메모리 Unified Diff + 온톨로지 What-If)을 제공하며, Ollama FIM 스트리밍, `llama-server /infill` 사이드카, 투기적 프리픽스 캐시, NEP, 증분 AST 인덱싱, 로컬 벡터 캐시, `esbuild` 웹 빌드 파이프라인(`2.45 MB` / `2.5 MB` 예산 이내)을 지원합니다.
- **폐쇄망 사내 GPU·LoRA 바인딩 & `CALF Efficiency`**: 사내 RFC1918 OpenAI 호환·Ollama GPU 서버 및 검증된 `.gguf` LoRA 어댑터(`O_NOFOLLOW`, 비실행 비트, GGUF 매직, SHA-256) 자동 바인딩과 오프라인 LoRA 학습 레시피 출력, `CALF Efficiency`(위험도 `light`/`strict` 분류·영향 테스트·실패 로그 압축·시크릿 마스킹·독립 `CALF/Harness` 읽기 전용 감지), 중앙 정책 엔진, 해시 체인 SIEM JSONL 감사 로그, SSH stdio v2 원격 RPC를 포함합니다.
- **3종 OS 검증·서명·릴리즈 (`51`개 에셋)**: Rust `290/290` + 통합 `6/6`, JS `125/125` + 서명 `6/6`, 위생 검사 `block: 0 / warn: 0`, `bench-coding-20` 모크 `20/20`, 3종 OS 네이티브 CI(`macos-15`, `ubuntu-24.04`, `windows-2022`) 통과. macOS `arm64` `Local`·`Desktop` DMG는 Developer ID 서명·Apple 공증·스테이플을 완료했고, Linux·Windows 아카이브는 RSA-4096 GPG 분리 서명(`.asc` / `.zip.asc`)과 `EXTERNALLY_ANCHORED` PQC 매니페스트를 제공합니다.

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

## 다운로드 (`v1.9.36` 릴리스 — Minimal-TCB · Tauri Desktop 분리 배포)

모든 배포 패키지, SHA-256/384/512 체크섬, RSA-4096 GPG 분리 서명(`.asc` / `.zip.asc`), PQC 앵커 `.release-manifest.json`, `SHA256SUMS.txt`, CycloneDX/SPDX SBOM(`292` 컴포넌트)은 [GitHub Releases (`v1.9.36`)](https://github.com/VibePackr/CALF_CodeWorks/releases/tag/v1.9.36)에서 내려받을 수 있습니다.

### 1) Pure-Rust Minimal-TCB (`Node 0 B` · `Tauri 0 B` · `JIT 0 B`)
Tauri·Node.js·JIT RWX 없이 순수 Rust 호스트(`calf-codeworks`)와 격리 브라우저 셸로 동작하는 경량 `Core` 에디션입니다(모델 미내장; 로컬 Ollama `granite4:micro`, `llama-server /infill`, 사내 RFC1918 GPU 서버, Agent CLI, 서명된 `--model-dir` 모델 팩 연결).

| OS / 아키텍처 | 파일명 | 크기 | SHA-256 | 서명 · 검증 상태 |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-1.9.36-macos-arm64.dmg` | 28.7 MiB (`30,103,469` B) | `7141a240fc4a72af3dade81f04474f704118b6f0c2f283c38baa285cb90d0c48` | Developer ID 서명, Apple 공증·스테이플 (`core` Minimal-TCB, JIT 권한 없음, SBOM `292` 컴포넌트) |
| **Linux** (`x86_64`) | `CodeWorks-Local-1.9.36-linux-x86_64.tar.gz` | 27.5 MiB (`28,797,642` B) | `d6b5dd7f7a82f69d536abe765c30f247f4fd259898dbb12899bb304bcfc62365` | ELF W^X 하드닝, RSA-4096 GPG 분리 서명(`.asc`), `EXTERNALLY_ANCHORED` PQC 매니페스트 |
| **Linux** (`amd64` `.deb`) | `codeworks-local_1.9.36_amd64.deb` | 20.6 MiB (`21,646,080` B) | `418ddc46ab9e8ce6ed89995082e93a844f10ee8c576f39a0ede7a6ef6345ccca` | RSA-4096 GPG 분리 서명(`.asc`) |
| **Windows** (`x86_64`) | `CodeWorks-Local-1.9.36-windows-x86_64.zip` | 27.7 MiB (`29,054,344` B) | `b2476320372f78960b764e08160f52501716d3ba7f141152a424070d108ae517` | PE32+ W^X/CFG, 런타임 검증 완료, RSA-4096 GPG `.zip.asc`, `EXTERNALLY_ANCHORED` 매니페스트 (`authenticode_signed: false`) |

### 2) Tauri Desktop (`CodeWorks Desktop.app` / `codeworks-desktop` + Pure-Rust 호스트)
네이티브 OS WebView 셸(`calf-codeworks-desktop`, 네이티브 메뉴바 통합)과 순수 Rust 호스트(`calf-codeworks`)를 결합한 `Core` 데스크톱 에디션입니다(모델 미내장; 로컬 Ollama `granite4:micro`, `llama-server /infill`, 사내 RFC1918 GPU 서버, Agent CLI, 서명된 `--model-dir` 모델 팩 연결).

| OS / 아키텍처 | 파일명 | 크기 | SHA-256 | 서명 · 검증 상태 |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Desktop-1.9.36-macos-arm64.dmg` | 32.3 MiB (`33,819,881` B) | `be2c998a25d9d05018eab4730fa5e4dd56b9827575058edbfcb4c1e9679987ee` | Developer ID 서명, Apple 공증·스테이플 (`CodeWorks Desktop.app`, `EXTERNALLY_ANCHORED` 매니페스트, 스모크 exit `0`) |
| **Linux** (`x86_64`) | `CodeWorks-Desktop-1.9.36-linux-x86_64.tar.gz` | 29.4 MiB (`30,838,020` B) | `4bb90c1aef5b9d9d55aae3e9466918a7d4fe03076b566f798a883cc3b328e852` | `WebKit2GTK`, RSA-4096 GPG 분리 서명(`.asc`), `EXTERNALLY_ANCHORED` PQC 매니페스트 |
| **Linux** (`amd64` `.deb`) | `codeworks-desktop_1.9.36_amd64.deb` | 22.1 MiB (`23,134,828` B) | `3c047656c06c06939387575ea3ad99642b61e33abe6985e37fc40bdd5119d358` | `WebKit2GTK`, RSA-4096 GPG 분리 서명(`.asc`) |
| **Windows** (`x86_64`) | `CodeWorks-Desktop-1.9.36-windows-x86_64.zip` | 29.8 MiB (`31,270,324` B) | `93f162daaa674d718a8792f4f1b44afa5c350bbf8f07a9eb1b3689f7e9a13990` | PE32+ W^X/CFG, 런타임 검증 완료, RSA-4096 GPG `.zip.asc`, `EXTERNALLY_ANCHORED` 매니페스트 (`authenticode_signed: false`) |

무결성 검증 (GPG 키 지문 `ACA5F7AA0AE883F659BA9F54F5E7BE4876AA2A15`):
```sh
shasum -a 256 -c SHA256SUMS.txt
gpg --import *-gpg-pubkey.asc
gpg --verify CodeWorks-Local-1.9.36-linux-x86_64.tar.gz.asc CodeWorks-Local-1.9.36-linux-x86_64.tar.gz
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
