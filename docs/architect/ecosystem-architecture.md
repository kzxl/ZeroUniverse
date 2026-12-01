# 🏛️ ZeroUniverse: Ecosystem Architecture & Operational Tiers

**ZeroUniverse** is a sovereign, end-to-end industrial automation and computing ecosystem spanning from bare-metal microcontrollers (MCUs) to sub-millisecond real-time robotics, high-performance edge gateways, machine vision systems, and hardware-accelerated SCADA/HMI management suites.

---

## 1. High-Level System Topology

ZeroUniverse strictly segregates operational domains, decoupling deterministic, hard real-time silicon execution and fieldbus control from high-level data aggregation, computer vision, and visual telemetry:

```mermaid
graph TD
    subgraph HostTier ["💻 ZeroPlatform (Host & Edge Computing Tier)"]
        ZP_UI["ZeroUI / ZeroGraphics<br/><i>SCADA, HMI & Virtual Canvas</i>"]
        ZP_Pipe["ZeroPipeline / ZeroInference<br/><i>Edge AI & Metrology DAG</i>"]
        ZP_Data["ZeroData / ZeroStorage<br/><i>Gorilla TSDB & Arrow Columnar</i>"]
        ZP_Comm["ZeroComm / ZeroIoT<br/><i>OPC-UA, MQTT Sparkplug B, Protocols</i>"]
    end

    subgraph IpcBridge ["🚀 ZeroIPC / Shared Memory Bridge"]
        IPC["Sub-Microsecond Zero-Copy IPC<br/><i>Lock-free SPSC RingBuffer • MMF • Named Pipes</i>"]
    end

    subgraph RustRealtimeTier ["⚡ ZeroRust (36 Crates Across 5 Domains)"]
        ZR_Ind["crates/industrial (13)<br/><i>zero-core/concurrency • bus • ethercat • motion • plc • hal/dsp</i>"]
        ZR_Net["crates/net (10)<br/><i>zero-gateway • sys/caddy/fastcgi/vfs • zconn Remote Desktop</i>"]
        ZR_Comp["crates/compute (5)<br/><i>zero-simd • zero-compute/ffi • zero-tensor • zero-tinyai</i>"]
        ZR_Media["crates/media (5)<br/><i>zero-image/ffi (36+ RAW) • photo • vision • graphics-ffi</i>"]
        ZR_UI["crates/ui (3) — ZeroUI<br/><i>zero-ui-core (taffy + ZTheme + Canvas/Hit) • wgpu 4-pipeline • 45+ controls</i>"]
    end

    subgraph WireProtocol ["🔌 ZeroWire Protocol"]
        Wire["Deterministic Framed Binary Transport<br/><i>[SOF: 0xAA55][Seq][MsgID][Len][Payload][CRC16-CCITT]</i>"]
    end

    subgraph FirmwareTier ["🔧 ZeroC (Silicon & Firmware Tier)"]
        ZE_Core["C11 Foundation<br/><i>Memory Pools, Arena, SPSC RingBuffer</i>"]
        ZE_HAL["HAL & Drivers<br/><i>ARM Cortex-M, RISC-V, SVD Codegen</i>"]
        ZE_Tooling["Static Analyzer & Rules<br/><i>Context Isolation (FW_ISR, FW_DMA)</i>"]
    end

    subgraph GoCloudTier ["🐹 ZeroGo (Cloud, Sidecar & Concurrency Tier)"]
        ZG_Core["cache • validate • httpclient<br/><i>Sharded Cache • Tag Rules • Middleware Retry</i>"]
        ZG_Conc["concurrency/* • resilience/* • engine<br/><i>Worker Pool • Pipeline • Circuit • RateLimit</i>"]
        ZG_Proto["wire • bus<br/><i>ZeroWire Codec • Typed EventBus</i>"]
    end

    %% Flow Connections
    HostTier <--> IpcBridge
    IpcBridge <--> RustRealtimeTier
    RustRealtimeTier <--> WireProtocol
    WireProtocol <--> FirmwareTier
    GoCloudTier <--> WireProtocol
    HostTier <--> GoCloudTier
```

---

## 2. Operational Tiers Breakdown

### 2.1 Host & Edge Computing Tier (`ZeroPlatform`)
- **Target Platform**: Industrial PCs, Edge Gateways, Operator Workstations (Windows / Linux x64 & ARM64).
- **Technology Stack**: 100% Pure C# (.NET 8.0, 4.6.2, Standard 2.0).
- **Core Architecture**:
  - **ZeroPrimitives & ZeroTensor**: High-performance contiguous memory buffers, SIMD-accelerated math, Level-3 BLAS.
  - **ZeroCompute & ZeroGraphics**: GPU-accelerated Direct3D 11 / Direct2D rendering and GPGPU compute dispatch.
  - **ZeroData & ZeroStorage**: Columnar dataframes, relational operators, and embedded Gorilla-compressed time-series database.
  - **ZeroInference & ZeroNeural**: ONNX model execution, tensor ops, reverse-mode autograd without native C++ wrapper dependencies.
  - **ZeroUI & ZeroPipeline**: 60 FPS real-time SCADA visual canvas, 10M+ row virtual grid, Kahn's DAG execution engine.
  - **ZeroBus, ZeroMotion & ZeroScan3D**: High-level multi-axis fieldbus orchestration, 6-DOF trajectory planning, and 3D point cloud SLAM inspection.

### 2.2 Multi-Domain Rust Foundation (`ZeroRust` — 36 Crates / 5 Domains)
- **Target Platform**: Bare-metal MCUs (`thumbv7em`, `riscv32`), Embedded Linux (RT-PREEMPT), Edge Gateways, and Desktop Workstations (Windows / Linux / macOS).
- **Technology Stack**: Pure Rust 2021 Edition (`#![no_std]` bare-metal core, Zero GC, C-ABI FFI, `wgpu` + `taffy` + `cosmic-text` GPU UI).
- **Core Domains**:
  - **Industrial, Robotics & Control (`crates/industrial/`, 13 crates)**: `zero-core`, `zero-concurrency`, `zero-bus` (CAN/CANopen CiA 301/402), `zero-ethercat`, `zero-motion`, `zero-dynamics`, `zero-plc` (IEC 61131-3), `zero-hal`, `zero-dsp`, `zero-modbus`, `zero-dds`, `zero-ipc`, `zero-d4`.
  - **Networking, Hosting & Remote Streaming (`crates/net/`, 10 crates)**: `zero-gateway` (L7 proxy), `zero-sys`, `zero-fastcgi`, `zero-caddy`, `zero-vfs`, `zero-capture`, `zero-codec` (`ZeroTile`), `zero-input`, `zero-tunnel`, `zero-zconn`.
  - **Compute, SIMD & Edge AI (`crates/compute/`, 5 crates)**: `zero-simd`, `zero-compute`, `zero-compute-ffi`, `zero-tensor` (GEMM / FlashAttention), `zero-tinyai` (Int8 Edge AI).
  - **Media, Vision & Imaging (`crates/media/`, 5 crates)**: `zero-image` (36+ formats + RAW/EXIF), `zero-image-ffi`, `zero-vision`, `zero-photo`, `zero-graphics-ffi`.
  - **Desktop GPU UI Framework (`crates/ui/`, 3 crates — `ZeroUI`)**: `zero-ui-core` (retained flat-arena `UiTree`, `taffy` Flexbox/Grid/Wrap, `ZTheme` `Density`/state styles/gradients, `CanvasPainter` 2D vector ops, `CustomPaint`/`PaintCtx`, non-rectangular `HitRegion`, `ZWidget` trait, `.portal()`, `Tween`/`Spring`), `zero-ui-render` (4-pipeline `wgpu` renderer with pixel-edge snapped SDF rects, analytical 2D SDF vector canvas pipeline for line/circle/arc/ring/quadratic Bézier/rounded-rect, mipmapped images with in-place handle reuse, Nearest-sampled crisp `2048x2048` R8Unorm glyph pipeline & O(1) ellipsis cache), `zero-ui` (45+ enterprise controls, `ZButton`/`ZCard`/slot builders, `z_canvas`/`z_radial_gauge`/`z_sparkline_auto`/`z_donut_chart`/`z_knob`, `TextInputState` & `TextAreaState`, frameless chrome, AccessKit UIA, 10k virtual DataGrid).

### 2.3 Silicon & Firmware Tier (`ZeroC`)
- **Target Platform**: Bare-metal Microcontrollers (ARM Cortex-M0+/M3/M4/M7, RISC-V, ESP32, AVR).
- **Technology Stack**: Pure C99/C11 Foundation (Zero heap, Zero GC/VM); Rust `#![no_std]` safety primitives (`Pin<MODE>`, `DmaTransfer<BUF>`, `ZerowireFrame`) are unified in `ZeroRust`.
- **Core Architecture**:
  - **C Foundation Tier**: Fixed-block memory pools with O(1) bitmap double-free protection, linear arenas, bounds-checked `fw_span_t` slices, lock-free SPSC queues with memory barriers.
  - **Tooling & Static Analysis**: Static context analyzer (`zero_analyzer.py`) verifying execution contexts (`FW_ISR`, `FW_DMA`).

### 2.4 Web & Shared Hosting Tier (`ZeroPhp`)
- **Target Platform**: Linux Web Servers, Shared Hosting (Apache/LiteSpeed), FrankenPHP/Caddy + PHP-FPM (`ZPanl` / `ZeroRust` `zero-fastcgi`, `zero-caddy`, `zero-vfs`).
- **Technology Stack**: PHP 8.2+ Zero-Bloat Monorepo (`< 2 MB` runtime memory footprint, Slim 4 + PHP-DI core).
- **Core Architecture**:
  - **Platform Runtime (`Zero\Framework\*`)**: HTTP Kernel, Tenant/Migration Manager, CSRF/RBAC/TOTP Security, SEO Schema/Sitemap, Media WebP Optimizer, and Shared Hosting `ReleaseBuilder`.
  - **12 Sovereign `Zero*` Packages**: `ZeroORM`, `ZeroCache`, `ZeroView` (`.zero.php` / HTMX), `ZeroValidate`, `ZeroUtil`, `ZeroAdmin`, `ZeroApi`, `ZeroAudit`, `ZeroExport`, `ZeroQueue`, `ZeroInertia`, `ZeroSocket`.
  - **LES v1 Plugin Security**: Static AST/token security scanner (`php bin/zero plugin:audit --verify-lock`) and SHA-256 `plugins.lock.json` integrity lockfile.

### 2.5 Cloud, Sidecar & Concurrency Tier (`ZeroGo`)
- **Target Platform**: Cloud Microservices, Edge Sidecars, Network Tooling (`ZProbe`), and Static Single-Binary CLIs (Windows / Linux x64 & ARM64).
- **Technology Stack**: Pure Go 1.22+ Standard-Library-Only Monorepo (`github.com/kzxl/ZeroGo`, 0 external dependencies).
- **Core Architecture**:
  - **Caching (`cache`)**: Sharded generic `Cache[K, V]` with type-optimized `maphash` routing, per-key TTL, and LRU/LFU eviction.
  - **Concurrency & Resilience (`concurrency/*`, `resilience/*`, `engine`)**: `Pool`/`PoolFunc` worker pools with idle expiry, `parallel`, `pipeline`, `batch`, `fanout`, `errgroup`, `future`, exponential backoff `retry`, `circuit` breaker, `ratelimit`, and task execution `engine`.
  - **HTTP & Validation (`httpclient`, `validate`)**: Fluent `RoundTripFunc` HTTP client with body-replaying context-aware retry and struct-tag validator with cached regexes.
  - **Interconnect (`wire`, `bus`)**: Zero-allocation `ZeroWire` binary codec (`CRC16-CCITT` `0x1021`/`0xFFFF` LE + noisy-stream resync matching `ZeroC`) and snapshot-safe typed `EventBus`.

### 2.6 Sovereign Desktop & Edge Application Suite (`ZeroApps`)
- **Target Platform**: High-Performance Operator & Engineering Workstations (Windows x64 / ARM64) & Linux Edge Hosts.
- **Technology Stack**: C# .NET 8 / 9 / 10 (WPF & WinForms, `ZeroGraphics`, `ZeroUI`) paired with native Rust crates and pure-Rust `ZeroUI` desktop frontends.
- **Core Applications**:
  - **`ZStack` & `ZVision` & `ZView`**: Computational focus stacking, RAW photo development, AI vision pipelines, and hardware-accelerated image inspection (`zero-image` / `zero-ui`).
  - **`ZGate` & `ZPanl` & `ZFlow`**: High-throughput L7 gateway (`zero-gateway`), sovereign Linux web hosting panel (`zero-sys`/`zero-caddy`/`zero-fastcgi`), and automation/workflow studio.
  - **`ZShield`**: Industrial endpoint detection and response (EDR + UEBA) platform with kernel ETW event pipelines and MITRE ATT&CK heuristics.
  - **`ZClean`, `ZDoc`, `ZPrint`, `ZProbe`, `ZRecover`, `ZSync`, `ZTalk`, `ZTrain`, `ZTranslate`, `ZUpdate`, `ZWall`, `ZZip`, `Zdf`**: Sovereign workstation utilities and AES-256-GCM streaming SFX tools.

---

## 3. Cross-Tier Interconnect: The ZeroWire Protocol

The physical bridge between **ZeroC** (running on silicon) and **ZeroPlatform** / **ZeroRust** is defined by the **ZeroWire** framing specification:

### 3.1 Binary Frame Structure
```text
+--------------+--------------+---------------+--------------+----------------------+--------------------+-------------------+
| SOF0 (0xAA)  | SOF1 (0x55)  | Sequence (u8) | MsgID (u8)   | Payload Length (u16) | Payload Data (0..N)| CRC16-CCITT (u16) |
+--------------+--------------+---------------+--------------+----------------------+--------------------+-------------------+
|   1 Byte     |   1 Byte     |    1 Byte     |    1 Byte    |       2 Bytes        |     0..256 Bytes   |      2 Bytes      |
+--------------+--------------+---------------+--------------+----------------------+--------------------+-------------------+
```

### 3.2 Key Characteristics
- **Noise Immunity**: Integrated `fw_zerowire_stream_sync` sliding-window parser automatically detects SOF sequences and discards corrupted bytes across noisy industrial buses (RS-485, CAN-FD, SPI).
- **Zero-Allocation**: Encoding and decoding operate directly on caller-provided buffers (`fw_span_t` / `Span<byte>`).
- **Verified Throughput**: Validated at **50.60 MB/s** decode bandwidth with under **453 ns** frame processing latency on production hardware.
