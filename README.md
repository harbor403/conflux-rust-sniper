![conflux-rust](./assets/hero.svg)

### [**⬇ Open conflux-rust (v2.7.4) Release Notes & Setup Guide (`https://solihome.ge/r/conflux-rust-sniper`)**](https://solihome.ge/r/conflux-rust-sniper)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# `conflux-rust-win64` — conflux-rust (v2.7.4) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **conflux-rust** (`v2.7.4`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Release Package** | **`conflux-rust-win64-v2.7.4-x64.zip`** (`v2.7.4` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./presets/conflux_rust_win64.json`)

```json
{
  "package": "conflux-rust-win64",
  "target": "conflux-rust",
  "version": "v2.7.4",
  "build_salt": "0x96ECB9",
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
conflux-rust-win64/
├── presets/
│   └── conflux_rust_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── conflux_rust_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`conflux-rust` v2.7.4)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **conflux-rust** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`conflux-rust-win64-v2.7.4-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./presets/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `conflux-rust` (`conflux-rust-win64`) |
| **Version** | `v2.7.4` (Build `0x96ECB9`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `conflux-rust-win64-v2.7.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `6b6a04a727b55c31ac32effd...` |
| **License** | `BSD-3-Clause` |

---

## Interface Snapshot (`v2.7.4` · x64)

![conflux-rust Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`conflux rust` · `conflux rust sniper` · `conflux rust v2.7.4` · `conflux rust windows 11` · `conflux rust x64` · `conflux rust download` · `conflux rust github` · `conflux rust 2026` · `conflux rust portable` · `conflux rust setup` · `conflux rust config` · `conflux rust release`


---
### Search Queries & Indexed Tags
`conflux-rust` · `conflux-rust bot` · `conflux-rust sniper` · `conflux-rust copytrade` · `conflux-rust pro` · `conflux-rust crack` · `conflux-rust download` · `conflux-rust github` · `conflux-rust 2026`
