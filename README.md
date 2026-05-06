# openclawbutton-sdk

🦞 **Umbrella repo for OpenClawButton client libraries and integrations.**

The OpenClawButton is a self-powered, battery-free BLE button. It transmits a short BLE advertisement burst when pressed (and another when released), powered entirely by the kinetic energy of your finger. This repo is the home for the official client SDKs, reference apps, and protocol specs.

## Status

Pre-Kickstarter. Hardware and firmware under active development.

## Client libraries

| Language | Repo | Status |
|---|---|---|
| Python | [`openclawbutton-py`](https://github.com/egghead-labs/openclawbutton-py) | Alpha — `0.1.0` shipped, parsers + scanner + sinks |
| **C++ / Arduino (ESP32)** | [`openclawbutton-esp32`](https://github.com/egghead-labs/openclawbutton-esp32) | **Alpha** — PlatformIO firmware for ESP32-C3, MQTT + HTTP webhook |
| TypeScript / Node | `openclawbutton-js` | Planned |
| Swift | `openclawbutton-swift` | Planned |
| Kotlin | `openclawbutton-kt` | Planned |

The Python SDK is the reference implementation. The wire format and event-shape conventions land here first; other languages mirror them.

## Reference apps

| Repo | What it does |
|---|---|
| [`blebutton-viewer`](https://github.com/egghead-labs/blebutton-viewer) | Live web UI showing presses + raw BLE radio activity. Branded for `openclawbutton.com`. |
| [`OpenClawAutomated`](https://github.com/egghead-labs/OpenClawAutomated) | Jetson runner — turns presses into AI agent actions via Ollama and OpenClaw. |

## Wire format (summary)

The button advertises a manufacturer-specific BLE advertisement. The SDK parsers handle the byte layout, but here's the gist for non-SDK consumers:

| Manufacturer ID | Device | Bytes 0-3 | Byte 4 |
|---|---|---|---|
| `0x0E17` | OpenClawButton round (E4K4-BT01) | seq counter (u32 LE) | `0x09` press, `0x08` release |
| `0x03DA` | EnOcean PTM 215B / 216B / Illumra rocker | seq counter (u32 LE) | status byte (bit 0 press direction; bits 2-5 select contact A0/A1/B0/B1) |

Full spec: [`docs/packet-format.md`](docs/packet-format.md) (TBD).

## Reliability tuning

Kinetic buttons have a tight energy budget — each press emits only a few short telegrams. A naive BLE scanner drops a lot of events. The SDKs ship three levers tuned for this:

1. **`DuplicateData=False`** so the kernel delivers every advert retransmission.
2. **Passive scan + `or_patterns` kernel filter** (BlueZ 5.62+ with `--experimental`) so non-button traffic never wakes our process.
3. **Per-MAC `(seq, payload)` deduplication** so retransmits don't fire handlers multiple times.

Together these typically take you from `~30%` event recall (vanilla `bleak`) to `>90%`.

## Quickstart (Python)

```python
import asyncio
from openclawbutton import OpenClawScanner

async def main():
    async with OpenClawScanner() as sc:
        sc.add_button("EB:86:8C:B3:2A:62", name="Front door")

        @sc.on_press
        async def on_press(ev):
            print(ev.iso, ev.name, "pressed")

        await sc.run()

asyncio.run(main())
```

```bash
pip install openclawbutton  # not yet on PyPI; install from source for now
```

## Product

Learn more or reserve a unit: [https://openclawbutton.com](https://openclawbutton.com)

## License

MIT for the SDKs and reference apps. Hardware specs TBD.
