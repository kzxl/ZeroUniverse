# 🌌 ZeroUniverse: Sovereign Multi-Language Computing Ecosystem

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![ZeroPlatform](https://img.shields.io/badge/ZeroPlatform-40%20Subsystems-blue.svg)](https://github.com/kzxl/ZeroPlatform)
[![ZeroRust](https://img.shields.io/badge/ZeroRust-5%20Domains%20%E2%80%A2%2036%20Crates-orange.svg)](https://github.com/kzxl/ZeroRust)
[![ZeroPhp](https://img.shields.io/badge/ZeroPhp-12%20Packages%20(%3C2MB)-purple.svg)](https://github.com/kzxl/ZeroPhp)
[![ZeroGo](https://img.shields.io/badge/ZeroGo-6%20Pillars%20%E2%80%A2%200%20Deps-00ADD8.svg)](https://github.com/kzxl/ZeroGo)
[![Zero-Dependency Core](https://img.shields.io/badge/Core%20Dependencies-0%20External-brightgreen.svg)]()
[![Status: Active Development](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)]()

**ZeroUniverse** is a sovereign, multi-language computing ecosystem spanning bare-metal microcontrollers (`ZeroC`), sub-millisecond real-time robotics, networking, SIMD/AI compute, imaging & GPU desktop UI (`ZeroRust`), high-performance industrial PC/SCADA suites (`ZeroPlatform`), cloud sidecar & concurrency toolkits (`ZeroGo`), and zero-bloat web & shared-hosting platforms (`ZeroPhp`).

---

## 🏛️ Ecosystem Architecture

ZeroUniverse decouples deterministic, hard real-time silicon execution and fieldbus control from high-level data aggregation, networking, imaging, and visual telemetry via a sovereign multi-language topology bridged by the **ZeroWire** and **ZeroIPC** protocols:

```text
                       ┌────────────────────────────────────────────────────────┐
                       │         ZeroPlatform (.NET 8/9/10) & ZeroApps          │
                       │  Desktop HMI • SCADA • ZView • ZGate • ZPanl • Vision  │
                       └───────────────────────────▲────────────────────────────┘
                                                   │ zero-ipc / C-ABI FFI / gRPC
                                                   ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│                            ZeroRust (`zero-rs` · 5 Domains · 36 Crates)                        │
├───────────────────────────────┬───────────────────────────────┬────────────────────────────────┤
│  Industrial & Robotics (13)   │   Networking & ZConn (10)     │     Compute & Edge AI (5)      │
│ • zero-core / concurrency     │ • zero-gateway / caddy        │ • zero-simd (AVX2/NEON)        │
│ • zero-bus / ethercat         │ • zero-sys / fastcgi / vfs    │ • zero-compute / compute-ffi   │
│ • zero-motion / dynamics      │ • zero-capture / codec        │ • zero-tensor (GEMM/Attention) │
│ • zero-plc / hal / dsp        │ • zero-input / tunnel         │ • zero-tinyai (Int8 Edge AI)   │
│ • zero-modbus / dds / ipc/d4  │ • zero-zconn (Remote HMI)     │                                │
├───────────────────────────────┴───────────────────────────────┴────────────────────────────────┤
│            Media & Imaging (5)               │          ZeroUI GPU Desktop (3)                 │
│ • zero-image / image-ffi (36+ formats + RAW) │ • zero-ui-core (taffy + ZTheme + Canvas/Hit)    │
│ • zero-photo / graphics-ffi / vision         │ • zero-ui-render (4-pipeline wgpu + glyph/SDF)  │
│                                              │ • zero-ui (45+ controls + Vector Canvas + Grid) │
└──────────────────────────────────────────────┴─────────────────────────────────────────────────┘
                                                   ▲
                                                   │ SPI / CAN / UART / ZeroWire
                                                   ▼
                       ┌────────────────────────────────────────────────────────┐
                       │                 ZeroC (C11 / Firmware)                 │
                       │  Bare-Metal MCUs • Zero-Heap Pools • Ultra-Low Latency │
                       └────────────────────────────────────────────────────────┘
```

- **Host & Edge Computing Tier (`ZeroPlatform`)**: 100% pure C# industrial PC / SCADA framework (40 autonomous subsystems).
- **Real-Time Robotics, Edge Infra, Compute, Media & GPU UI Tier (`ZeroRust`)**: 36 pure-Rust crates across 5 domains — `#![no_std]` bare-metal robotics/fieldbus (`crates/industrial`), L7 gateway/hosting/remote-desktop (`crates/net`), SIMD/Tensor/Edge-AI compute (`crates/compute`), 36+ format RAW imaging & vision (`crates/media`), and pure-Rust `wgpu` + `taffy` + `cosmic-text` desktop UI (`crates/ui` / `ZeroUI`).
- **Silicon & Firmware Tier (`ZeroC`)**: Deterministic pure C99/C11 real-time MCU framework.
- **Web & Shared Hosting Tier (`ZeroPhp`)**: Sovereign zero-bloat PHP 8.2+ full-stack framework (`< 2 MB` runtime footprint, 12 `Zero*` packages) pairing naturally with `ZPanl` and `ZeroRust` (`zero-fastcgi`, `zero-caddy`).
- **Cloud, Sidecar & Concurrency Tier (`ZeroGo`)**: Zero-dependency pure-Go toolkit (`cache`, `concurrency/*`, `resilience/*`, `httpclient`, `validate`, `engine`, `wire`, `bus`) for high-concurrency microservices, network probes, and ZeroWire sidecars.
- **Sovereign Desktop & Edge Application Suite (`ZeroApps`)**: Native utilities and industrial tools across C# .NET and pure-Rust `ZeroUI` (`ZClean`, `ZDoc`, `ZFlow`, `ZGate`, `ZPanl`, `ZPrint`, `ZProbe`, `ZRecover`, `ZShield`, `ZStack`, `ZSync`, `ZTalk`, `ZTrain`, `ZTranslate`, `ZUpdate`, `ZView`, `ZVision`, `ZWall`, `ZZip`, `Zdf`).
- **Interconnect Protocol (`ZeroWire`)**: Noise-resilient, zero-allocation binary transport.

👉 **[Read the Full Architecture & Operational Tiers Specification](docs/architect/ecosystem-architecture.md)**

---

## 📦 Primary Ecosystem Tiers & Repositories

| Tier | Repository | Tech Stack | Core Capabilities |
| :--- | :--- | :--- | :--- |
| **Host & Edge** | **[`kzxl/ZeroPlatform`](https://github.com/kzxl/ZeroPlatform)** | **100% Pure C#**<br/>*(.NET 8.0, 4.6.2, Standard 2.0)* | **40 sovereign subsystems**: HMI/SCADA (`ZeroUI`), Direct3D 11 (`ZeroGraphics`), Cryptography & Cyber-Defense (`ZeroSecurity`), TSDB (`ZeroStorage`), IoT Protocols (`ZeroIoT`), Vector PDF (`ZeroReports`), Acoustics (`ZeroAudioVisual`), 3D Digital Twin (`ZeroTwin3D`), Autonomous AI Agent (`ZeroAgent`), Industrial Fieldbus (`ZeroBus`), Motion & Kinematics (`ZeroMotion`), 3D SLAM (`ZeroScan3D`), etc. |
| **Rust Multi-Domain Foundation** | **[`kzxl/ZeroRust`](https://github.com/kzxl/ZeroRust)** | **Pure Rust**<br/>*(`#![no_std]` RT Core + Edge + `wgpu` GPU UI)* | **36 sovereign crates across 5 domains**:<br/>• **Industrial (13)**: `zero-core`, `zero-concurrency`, `zero-bus` (CAN/CANopen CiA 301/402), `zero-ethercat`, `zero-motion`, `zero-dynamics`, `zero-plc` (IEC 61131-3), `zero-hal`, `zero-dsp`, `zero-modbus`, `zero-dds`, `zero-ipc`, `zero-d4`.<br/>• **Networking (10)**: `zero-gateway`, `zero-sys`, `zero-fastcgi`, `zero-caddy`, `zero-vfs`, `zero-capture`, `zero-codec`, `zero-input`, `zero-tunnel`, `zero-zconn`.<br/>• **Compute & AI (5)**: `zero-simd`, `zero-compute`, `zero-compute-ffi`, `zero-tensor` (GEMM/FlashAttention), `zero-tinyai` (Int8 Edge AI).<br/>• **Media & Vision (5)**: `zero-image` (36+ formats + RAW/EXIF), `zero-image-ffi`, `zero-vision`, `zero-photo`, `zero-graphics-ffi`.<br/>• **Desktop GPU UI (3)**: `zero-ui-core`, `zero-ui-render`, `zero-ui` (`ZeroUI` — 45+ controls, 4-pipeline `wgpu` SDF/2D vector canvas/image/crisp glyph renderer, `CustomPaint`/`HitRegion`/`ZWidget`, `z_canvas`, `z_radial_gauge`, `z_sparkline_auto`, `z_donut_chart`, `z_knob`, portal overlays, 10k virtual DataGrid, AccessKit UIA). |
| **Silicon & Firmware** | **[`kzxl/ZeroC`](https://github.com/kzxl/ZeroC)** | **Pure C99/C11**<br/>*(Zero Heap, Zero GC/VM)* | Zero-cost memory safety (`fw_span_t`, O(1) bitmap pool, arena), lockless SPSC queues, ZeroWire, crypto (SHA-256, ChaCha20), DSP filters, NVS/OTA, and compile-time ISR context analyzer. |
| **Web & Shared Hosting** | **[`kzxl/ZeroPhp`](https://github.com/kzxl/ZeroPhp)** | **PHP 8.2+ (Zero-Bloat)**<br/>*(< 2 MB Footprint)* | `Zero\Framework\*` runtime + **12 sovereign `Zero*` packages**: `ZeroORM`, `ZeroCache`, `ZeroView` (`.zero.php` / HTMX), `ZeroValidate`, `ZeroUtil`, `ZeroAdmin`, `ZeroApi`, `ZeroAudit`, `ZeroExport`, `ZeroQueue`, `ZeroInertia`, `ZeroSocket`; LES v1 plugin audit & `ZPanl` / `zero-fastcgi` integration. |
| **Cloud, Sidecar & Concurrency** | **[`kzxl/ZeroGo`](https://github.com/kzxl/ZeroGo)** | **Pure Go 1.22+**<br/>*(0 External Deps)* | **6 modular pillars**: `cache` (sharded `maphash` LRU/LFU + TTL), `concurrency/*` (`pool`, `parallel`, `pipeline`, `batch`, `fanout`, `errgroup`, `future`), `resilience/*` (`retry`, `circuit`, `ratelimit`), `httpclient`, `validate`, plus `engine`, `wire` (`ZeroWire` codec), and `bus` (typed `EventBus`). |
| **Desktop & Edge Apps** | **`ZeroApps`** | **C# .NET & Pure Rust (`ZeroUI`)** | Sovereign suites: `ZClean`, `Zdf`, `ZDoc`, `ZFlow`, `ZGate`, **[`ZPanl`](https://github.com/kzxl/ZPanl)**, `ZPrint`, `ZProbe`, `ZRecover`, `ZShield` (Industrial EDR + UEBA), `ZStack` (Focus Stacking Studio), `ZSync`, `ZTalk`, `ZTrain`, `ZTranslate`, `ZUpdate`, `ZView`, `ZVision`, `ZWall`, and `ZZip`. |
| **Interconnect** | **`ZeroWire` Protocol** | **Shared C-ABI & C# Engine** | Deterministic binary framing with CRC16-CCITT integrity, sliding-window stream resynchronization, and zero-allocation framing. |

---

## ⚡ Performance Highlights Across the Universe

- **Host Tier (`ZeroPlatform`)**: 60 FPS oscilloscope waveforms, 10M+ rows virtual SCADA grid, 1.37 bytes/sample TSDB compression, 40 autonomous subsystems with 100% test pass.
- **Rust Multi-Domain & GPU UI Tier (`ZeroRust`)**: **36 crates across 5 domains**; zero-heap `#![no_std]` fieldbus & motion hot-paths (EtherCAT DC sync, $O(N)$ RNEA dynamics, IEC 61131-3 Soft-PLC, Micro-ROS CDR, Int8 TinyAI); L7 gateway & `ZeroTile` remote desktop streaming; 36+ format RAW decoding; and **`ZeroUI`** delivering **241–448 FPS** in `wgpu` benchmarks (**39.9x–52.5x** faster than WinForms on 500 live controls; **10.9x–20.5x** faster on 10k virtual DataGrid), 4-pipeline GPU 2D SDF vector canvas + crisp glyph rendering, `59/59` ZeroUI unit tests + headless smoke tests passing with zero warnings.
- **Firmware Tier (`ZeroC`)**: 0.968x zero-cost memory abstraction overhead, 18.94 ns/alloc memory pool with double-free protection, 297.8 Million Ops/sec lock-free SPSC queues, 8/8 hardened CTest suites passed (100%).
- **Web Tier (`ZeroPhp`)**: 1.46 MB base / 1.99 MB peak memory (0.82 MB API preset), 12,405–23,325 RPS, 388 PHPUnit tests (1,790 assertions) passing across Platform + 12 `Zero*` packages.
- **Cloud & Sidecar Tier (`ZeroGo`)**: 0 external dependencies; `wire.EncodeInto`/`DecodeInto` at `51.6 ns/op` with `0 B/op` (`0 allocs/op`), sharded `cache` at `86.7–106.2 ns/op`, and **153 unit test suites** + **7 benchmarks** passing (`go vet ./...`, `go build ./...` exit 0).

---

## 🚀 Quick Start Navigation

### Host Development (.NET)
```bash
cd ZeroPlatform
.\clone-ecosystem.ps1
dotnet build ZeroPlatform.slnx -c Release
dotnet test ZeroPlatform.slnx
```

### Multi-Domain Rust & ZeroUI (`ZeroRust`)
```bash
cd ZeroRust
cargo test --workspace
cargo test -p zero-ui-core -p zero-ui-render -p zero-ui --lib --examples
cargo clippy --workspace --all-targets -- -D warnings
```

### Firmware Development (C11)
```bash
cd ZeroC
powershell -ExecutionPolicy Bypass -File scripts/build_and_test.ps1
```

### Web & Shared Hosting Development (PHP 8.2+)
```bash
cd ZeroPhp
composer test
php bin/zero plugin:audit --verify-lock
```

### Cloud, Sidecar & Concurrency Tier (`ZeroGo`)
```bash
cd ZeroGo
go vet ./...
go test -count=1 ./...
go build ./...
```

---

## 📄 Authors & License

Architected and developed by **Phong Võ** (`kzxl`). Released under the permissive **MIT License**.
