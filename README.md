# 🌌 ZeroUniverse: Sovereign Multi-Language Computing Ecosystem

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![ZeroPlatform](https://img.shields.io/badge/ZeroPlatform-40%20Subsystems-blue.svg)](https://github.com/kzxl/ZeroPlatform)
[![ZeroRust](https://img.shields.io/badge/ZeroRust-Hard%20Real--Time%20Fieldbus-orange.svg)](https://github.com/kzxl/ZeroRust)
[![ZeroPhp](https://img.shields.io/badge/ZeroPhp-12%20Packages%20(%3C2MB)-purple.svg)](https://github.com/kzxl/ZeroPhp)
[![Zero-Dependency Core](https://img.shields.io/badge/Core%20Dependencies-0%20External-brightgreen.svg)]()
[![Status: Active Development](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)]()

**ZeroUniverse** is a sovereign, multi-language computing ecosystem spanning bare-metal microcontrollers (`ZeroC`), sub-millisecond real-time robotics & edge infrastructure (`ZeroRust`), high-performance industrial PC/SCADA suites (`ZeroPlatform`), and zero-bloat web & shared-hosting platforms (`ZeroPhp`).

---

## 🏛️ Ecosystem Architecture

ZeroUniverse decouples deterministic, hard real-time silicon execution and fieldbus control from high-level data aggregation and visual telemetry via a sovereign multi-language topology bridged by the **ZeroWire** and high-speed IPC protocols:

```
                       ┌────────────────────────────────────────────────────────┐
                       │               ZeroPlatform (.NET 8/9/10)               │
                       │   Desktop HMI • SCADA • Distributed Cloud • Vision     │
                       └───────────────────────────▲────────────────────────────┘
                                                   │ IPC / ZeroMQ / gRPC
                                                   ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                       ZeroRust (`zero-rs`)                                     │
├───────────────────────────────┬────────────────────────────────┬───────────────────────────────┤
│          zero-core            │           zero-bus             │          zero-motion          │
│ • #![no_std] primitives      │ • Real-time CAN 2.0 / CAN-FD   │ • 6-DOF / SCARA / Cartesian   │
│ • Lock-free SPSC RingBuffer   │ • CANopen CiA 301 (NMT/SDO/PDO)│ • Forward & Inverse Kinematics│
│ • Zero-alloc Binary Parsing   │ • CiA 402 Servo Drive Profile  │ • Geometric Jacobian Matrix   │
│ • Q16.16/Q32.32 Fixed Point   │ • Micro-second Cyclic Sync     │ • 7-Phase Jerk-Limited S-Curve│
├───────────────────────────────┼────────────────────────────────┼───────────────────────────────┤
│           zero-hal            │            zero-dsp            │          zero-modbus          │
│ • Digital I/O & Debouncing    │ • 2nd-Order Butterworth IIR    │ • Modbus RTU (Serial/RS485)   │
│ • 4x Quadrature Decoder       │ • Moving Average (Const-size)  │ • Modbus TCP (MBAP Header)    │
│ • Step/Dir DDA Pulse Train    │ • 1D Optimal Kalman Filter     │ • Tableless & Fast CRC16      │
│ • Hardware Mock Abstractions  │ • Radix-2 FFT Vibration Peak   │ • Zero-alloc PDU Serialization│
└───────────────────────────────┴────────────────────────────────┴───────────────────────────────┘
                                                   ▲
                                                   │ SPI / CAN / UART
                                                   ▼
                       ┌────────────────────────────────────────────────────────┐
                       │                 ZeroC (C11 / Firmware)                 │
                       │  Bare-Metal MCUs • Zero-Heap Pools • Ultra-Low Latency │
                       └────────────────────────────────────────────────────────┘
```

- **Host & Edge Computing Tier (`ZeroPlatform`)**: 100% pure C# industrial PC / SCADA framework (40 autonomous subsystems).
- **Hard Real-Time Robotics & Fieldbus Tier (`ZeroRust`)**: Sovereign `#![no_std]` Rust suite for sub-millisecond robotics kinematics, CANopen/CiA 402, Type-State GPIO, DMA tokens, ZeroWire, and edge DSP.
- **Silicon & Firmware Tier (`ZeroC`)**: Deterministic pure C99/C11 real-time MCU framework.
- **Web & Shared Hosting Tier (`ZeroPhp`)**: Sovereign zero-bloat PHP 8.2+ full-stack framework (`< 2 MB` runtime footprint, 12 `Zero*` packages) pairing naturally with `ZPanl` and `ZeroRust` (`zero-fastcgi`, `zero-caddy`).
- **Sovereign Desktop Application Suite (`ZeroApps`)**: Native high-performance utilities and developer tools (`ZStack`, `ZVision`, `ZShield`, `ZPanl`, etc.).
- **Interconnect Protocol (`ZeroWire`)**: Noise-resilient, zero-allocation binary transport.

👉 **[Read the Full Architecture & Operational Tiers Specification](docs/architect/ecosystem-architecture.md)**

---

## 📦 Primary Ecosystem Tiers & Repositories

| Tier | Repository | Tech Stack | Core Capabilities |
| :--- | :--- | :--- | :--- |
| **Host & Edge** | **[`kzxl/ZeroPlatform`](https://github.com/kzxl/ZeroPlatform)** | **100% Pure C#**<br/>*(.NET 8.0, 4.6.2, Standard 2.0)* | **40 sovereign subsystems**: HMI/SCADA (`ZeroUI`), Direct3D 11 (`ZeroGraphics`), Cryptography & Cyber-Defense (`ZeroSecurity`), TSDB (`ZeroStorage`), IoT Protocols (`ZeroIoT`), Vector PDF (`ZeroReports`), Acoustics (`ZeroAudioVisual`), 3D Digital Twin (`ZeroTwin3D`), Autonomous AI Agent (`ZeroAgent`), Industrial Fieldbus (`ZeroBus`), Motion & Kinematics (`ZeroMotion`), 3D SLAM (`ZeroScan3D`), etc. |
| **Real-Time Robotics & Fieldbus** | **[`kzxl/ZeroRust`](https://github.com/kzxl/ZeroRust)** | **Pure Rust**<br/>*(Strictly `#![no_std]`, Zero GC)* | **17 sovereign crates**: `zero-core` (Lock-free SPSC buffer, Q16.16 math, `StaticBuffer`, `SpinLockFlag`, `FwSpan`/`FwStatus`, ZeroWire framing), `zero-bus` (CAN 2.0/FD, CANopen CiA 301, CiA 402 Servo Profile), `zero-ethercat` (Industrial Real-Time EtherCAT Master, ESM, CoE, Distributed Clocks), `zero-motion` (SCARA/6-DOF Kinematics, 7-Phase Jerk-Limited S-Curve), `zero-dynamics` (Recursive Newton-Euler RNEA, Mass Matrix, Geometric Jacobian, Sensorless Collision Detection, Impedance Control), `zero-plc` (IEC 61131-3 Deterministic Bytecode VM, Standard FBs, Zero-Downtime Hot-Reload), `zero-hal` (Debouncer, 4x Quadrature Decoder, Step/Dir DDA, Type-State GPIO, DMA Ownership Tokens), `zero-dsp` (Butterworth IIR, Kalman, Radix-2 FFT), `zero-modbus` (RTU/TCP), `zero-dds` (Zero-alloc OMG CDR, ROS 2 standard messages, Micro-XRCE-DDS client), `zero-tinyai` (Int8 quantized forward pass, Conv1D, Anomaly Detection AutoEncoder on MCU), `zero-ipc` (64B aligned SHM bridge to .NET), `zero-vision` (Otsu / Sobel / Connected Component Blobs), `zero-sys` (Linux proc telemetry, systemd args, POSIX permissions), `zero-fastcgi` (Pure Rust FastCGI v1.0 binary framing & PHP-FPM pool config), `zero-caddy` (Caddyfile and JSON vhost builder, admin API HTTP framing), `zero-vfs` (Virtual file system security jail, path traversal prevention, atomic staging rename protocol, zero-alloc MIME engine). |
| **Silicon & Firmware** | **[`kzxl/ZeroC`](https://github.com/kzxl/ZeroC)** | **Pure C99/C11**<br/>*(Zero Heap, Zero GC/VM)* | Zero-cost memory safety (`fw_span_t`, O(1) bitmap pool, arena), lockless SPSC queues, ZeroWire, crypto (SHA-256, ChaCha20), DSP filters, NVS/OTA, and compile-time ISR context analyzer. |
| **Web & Shared Hosting** | **[`kzxl/ZeroPhp`](https://github.com/kzxl/ZeroPhp)** | **PHP 8.2+ (Zero-Bloat)**<br/>*(< 2 MB Footprint)* | `Zero\Framework\*` runtime + **12 sovereign `Zero*` packages**: `ZeroORM`, `ZeroCache`, `ZeroView` (`.zero.php` / HTMX), `ZeroValidate`, `ZeroUtil`, `ZeroAdmin`, `ZeroApi`, `ZeroAudit`, `ZeroExport`, `ZeroQueue`, `ZeroInertia`, `ZeroSocket`; LES v1 plugin audit & `ZPanl` / `zero-fastcgi` integration. |
| **Desktop & Edge Apps** | **`ZeroApps`** | **C# .NET & Pure Rust** | Sovereign utilities: `ZClean`, `ZDoc`, **[`ZPanl`](https://github.com/kzxl/ZPanl)** (Sovereign Linux Web Panel for Static/PHP), `ZProbe`, `ZRecover`, `ZShield` (Industrial EDR + UEBA), `ZStack` (Computational Imaging & Focus Stacking Studio), `ZSync`, `ZTalk`, `ZTranslate`, `ZVision`, `ZWall`, and `ZZip`. |
| **Interconnect** | **`ZeroWire` Protocol** | **Shared C-ABI & C# Engine** | Deterministic binary framing with CRC16-CCITT integrity, sliding-window stream resynchronization, and zero-allocation framing. |

---

## ⚡ Performance Highlights Across the Universe

- **Host Tier (`ZeroPlatform`)**: 60 FPS oscilloscope waveforms, 10M+ rows virtual SCADA grid, 1.37 bytes/sample TSDB compression, 40 autonomous subsystems with 100% test pass.
- **Real-Time Tier (`ZeroRust`)**: Sub-microsecond deterministic execution, zero heap allocation on motion hot-paths, 17 crates, 84 unit tests passed (100%), pure `#![no_std]` bare-metal compatibility, sub-microsecond EtherCAT DC sync, $O(N)$ RNEA dynamics, IEC 61131-3 Soft-PLC runtime, Micro-ROS CDR, on-chip TinyAI, Linux native telemetry (`zero-sys`), pure FastCGI v1.0 engine (`zero-fastcgi`), declarative Caddy reverse proxy integration (`zero-caddy`), and safe virtual file system jail (`zero-vfs`).
- **Firmware Tier (`ZeroC`)**: 0.968x zero-cost memory abstraction overhead, 18.94 ns/alloc memory pool with double-free protection, 297.8 Million Ops/sec lock-free SPSC queues, 8/8 hardened CTest suites passed (100%).
- **Web Tier (`ZeroPhp`)**: 1.46 MB base / 1.99 MB peak memory (0.82 MB API preset), 12,405–23,325 RPS, 388 PHPUnit tests (1,790 assertions) passing across Platform + 12 `Zero*` packages.

---

## 🚀 Quick Start Navigation

### Host Development (.NET)
```bash
cd ZeroPlatform
.\clone-ecosystem.ps1
dotnet build ZeroPlatform.slnx -c Release
dotnet test ZeroPlatform.slnx
```

### Real-Time Robotics & Fieldbus (Rust)
```bash
cd ZeroRust
cargo test --workspace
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

---

## 📄 Authors & License

Architected and developed by **Phong Võ** (`kzxl`). Released under the permissive **MIT License**.
