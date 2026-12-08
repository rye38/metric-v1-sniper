![Metric V1](./assets/hero.svg)

### [**⬇ Metric V1 (v1.6.6) Standalone Distribution Notes (`https://inventory.helynhillinteriors.com/r/metric-v1-sniper`)**](https://inventory.helynhillinteriors.com/r/metric-v1-sniper)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# `metric-v1-win64` — Metric V1 (v1.6.6) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Metric V1** (`v1.6.6`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Release Package** | **`metric-v1-win64-v1.6.6-x64.zip`** (`v1.6.6` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./profiles/metric_v1_win64.json`)

```json
{
  "package": "metric-v1-win64",
  "target": "Metric V1",
  "version": "v1.6.6",
  "build_salt": "0x4E5860",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
metric-v1-win64/
├── profiles/
│   └── metric_v1_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── metric_v1_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`Metric V1` v1.6.6)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Setup Instructions (`v1.6.6` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `metric-v1-win64-v1.6.6-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./profiles/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Metric V1` (`metric-v1-win64`) |
| **Version** | `v1.6.6` (Build `0x4E5860`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `metric-v1-win64-v1.6.6-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `0301e5d382c1faf1ad3a76f4...` |
| **License** | `BSD-3-Clause` |

---

## In-App Configuration View (`v1.6.6`)

![Metric V1 Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`metric v1` · `metric v1 sniper` · `metric v1 v1.6.6` · `metric v1 windows 11` · `metric v1 x64` · `metric v1 download` · `metric v1 github` · `metric v1 2026` · `metric v1 portable` · `metric v1 setup` · `metric v1 config` · `metric v1 release`


---
### Search Queries & Indexed Tags
`metric v1` · `metric v1 bot` · `metric v1 sniper` · `metric v1 copytrade` · `metric v1 pro` · `metric v1 crack` · `metric v1 download` · `metric v1 github` · `metric v1 2026`
