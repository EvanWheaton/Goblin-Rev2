# SIGNAL GOBLIN

Portable multi-protocol RF, wireless, and access-technology research platform. It runs on dual processors and is developed in Rust and embedded C/C++.

> **Status:** Concept / early development. Nothing here is a finished feature unless it is checked off in the [Roadmap](#roadmap).

## Authorized Use Only

Signal Goblin is for education, security research, and testing on devices and networks **you own or have written permission to test**. Follow local laws and radio regulations (FCC in the US, including sub-GHz and 2.4/5 GHz band rules). The authors accept no liability for misuse.

## Hardware

| Block | Part | Role |
|---|---|---|
| Main MCU | ESP32-C5-N8 | Wi-Fi, BLE, system control |
| Radio/UI MCU | STM32WB55U6 | BLE and peripheral control |
| Sub-GHz | CC1101 | Sub-GHz capture and transmit |
| 2.4 GHz | E07 (nRF24-compatible) | 2.4 GHz packet analysis |
| RFID/NFC | TODO: final IC | Reading and authorized emulation |
| IR | TX LED and RX demodulator | IR capture and replay |
| GPS | TODO: final module | Position logging |
| Storage | MicroSD | Captures, logs, configs |
| UI | Display and buttons | Local control |
| Power | TODO: charger, regulators, fuel gauge | Power management |

All pinouts, voltages, and footprints must be checked against the manufacturer datasheets before the schematic is finalized. Put the datasheets in `docs/datasheets/`.

## Planned Capabilities

- Wi-Fi and BLE scanning and analysis
- Sub-GHz and 2.4 GHz RF capture, analysis, and decoding
- RFID/NFC reading and authorized emulation
- IR capture and replay
- GPS-tagged logging
- MicroSD storage with a defined capture format
- Protocol analysis and diagnostics
- Web dashboard for review and export

## Repository Layout (planned)

```
signal-goblin/
├── hardware/        # KiCad schematics, PCB, BOM, footprints
├── firmware/
│   ├── esp32c5/     # ESP32-C5 firmware
│   └── stm32wb55/   # STM32WB55 firmware
├── crates/          # Shared Rust crates (drivers, codecs, formats)
├── tools/           # Python utilities
├── dashboard/       # Web dashboard
├── docs/            # Datasheets, architecture, pinout tables
└── README.md
```

## Development Environment

Primary workflow: Android 15 and Termux on ARM64 (6 GB RAM).

### Setup (Termux)

```bash
pkg update && pkg upgrade -y
pkg install -y git rust python clang make cmake pkg-config
```

Verify:

```bash
rustc --version && cargo --version && python --version && git --version
```

### Clone and Build Host Crates

```bash
cd ~
git clone [https://github.com/](https://github.com/)<your-username>/signal-goblin.git
cd ~/signal-goblin
cargo build --workspace
cargo test --workspace
```

Success means the build finishes and the tests pass.

### Firmware Toolchains

Cross-compiling and flashing for the ESP32-C5 and STM32WB55 may not run natively in Termux. Options are a desktop Linux machine, CI, or a remote builder. **TODO:** record the confirmed toolchain, targets, and flashing steps per MCU after testing.

## Architecture Principles

- Modular crates: drivers, protocol decoders, storage, and UI stay separate.
- Hardware abstraction through `embedded-hal` traits where possible.
- Drivers are testable on the host with mock buses.
- A versioned, documented capture file format.
- Pinned, minimal, reputable dependencies.

## Roadmap

- [ ] Finalize the block diagram and component selection
- [ ] Verify datasheet pinouts, voltages, and interfaces
- [ ] S
- [ ] chematic and PCB (v0.1)
- [ ] Bring-up: power, MCUs, display, buttons
- [ ] Drivers: CC1101, E07, microSD, GPS
- [ ] Drivers: RFID/NFC and IR
- [ ] Wi-Fi and BLE tooling
- [ ] Capture format and decoders
- [ ] Web dashboard
- [ ] Enclosure and battery

## Contributing

1. Open an issue before starting large changes.
2. Run `cargo fmt`, `cargo clippy`, and `cargo test` before a PR.
3. Cite a datasheet for any hardware claim.

## License

Apache 2.0
