# AVCLAN Mockingboard

<img src="./hardware/pcbv1.png" width=500\>

This project adds Bluetooth audio to the stock head unit of compatible Toyota vehicles by
emulating an external CD changer. The Mockingboard communicates with the factory stereo head
unit over the AVC-LAN bus, Toyota's name for their messaging protocol over the NEC (now
Renesas) IEBus. Also included is a Wireshark dissector for IEBus and AVC-LAN. AVC-LAN is
sparsely documented publicly; this dissector collects what's known from prior art alongside
my own findings.

# Mockingboard features (v1):

- Bare-metal C/C++ firmware running on an ATtiny3216 (20MHz, 2kB SRAM).
  - Synchronous AVC-LAN bus read/writes bit-banged using timers and interrupts
- Select/switch between internal CD player and mockingboard by pressing the "CD" button
  (repeated presses toggle between internal and external CD players)
- Generally complete handling of physical interface (track next/prev, fast-forward/rewind,
  track/disk repeat and random; "scan" button and change disc buttons are currently
  unimplemented for lack of use/purpose)
- Play/pause, next/prev control of connected phones via headset functions (mimicking the
  button press on a wired headset; requires phone support and connection using a TRRS aux
  cable)

## New features (v2 hardware, in-progress)

- [x] FreeRTOS C/C++ firmware running on a Pico 2W (RP2350, 2x Cortex-M33 @ 150Mhz, 520kB SRAM)
  - [x] PIO state-machines (SMs) used to implement:
    - [x] AVCLAN bus (adds support for CSMA/CD; bit-level (incl. ACK/NAK) read/write
      operations now asynchronous)
    - [x] I2S audio
  - Audio codec with differential output (better rejection of electrical noise, e.g. from
    adjacent AVCLAN bus lines)
  - Switching regulator (easier assembly)
  - CAN transceiver (for TX only)
    - TX/RX activity indicated with LEDs for observability
- [ ] Bluetooth functionality (replaces headset jack in v1)
  - [ ] "Scan" button repurposed to enter bluetooth pairing mode
  - [x] Reconnects to the most recently used phone at startup
  - [x] Switch phones without disconnecting first: connecting from another paired phone
    takes over from the connected one
  - [x] Button actions (play/pause, next/prev track, ff/rw, shuffle) mapped to AVRCP
  - [x] Song info/status (time, etc) relayed to head-unit (i.e. time display matches actual
    song/audio time)
  - [x] Bluetooth audio (SBC codec)

# Helpful links/prior art:

- IEBus/AVCLAN decoder and message dumps (inc. a CD changer) for Sigrok
    - https://github.com/sigrokproject/sigrok-test/pull/22
    - https://github.com/sigrokproject/sigrok-dumps/pull/43
    - https://github.com/sigrokproject/libsigrokdecode/pull/106
- https://web.archive.org/web/20230319000356/http://softservice.com.pl/corolla/avc/avclan.php
- https://web.archive.org/web/20040617005106/http://www.interfacebus.com/Design_Connector_IEbus.html
- https://web.archive.org/web/2/https://old.pinouts.ru/Car-Stereo-Toyota-Lexus/Toyota_1990-2002_CD_Chang_pinout.shtml
- https://web.archive.org/web/20240519043021/https://pop.fsck.pl/hardware/toyota-corolla.html
- https://github.com/GadgetNutt/AVC-LAN-Module-Builder

# Firmware

### Building

1. Install cmake >= v3.30 and an ARM compiler, e.g. gcc-arm-none-eabi (GCC compiler for ARM
   architecture with no target OS and an embedded ABI)
2. Configure cmake with `cmake --preset pico2-gcc`
    - Trigger builds with e.g. `cmake --build out/build/pico2`
3. Start developing!

# Hardware

## First generation

See [here](hardware/mockingboard-v1/README.md) for details.

## Second generation

Under development!

# Protocol reverse-engineering

The "scripts/packet-analysis" folder contains a [Wireshark](https://www.wireshark.org/) [Lua
plugin](https://www.wireshark.org/docs/wsdg_html_chunked/wsluarm.html) that defines a
dissector for IEBUS and AVC-LAN messages.

The dissector's `known_devices` / `known_actions` tables are the source of truth for AVC-LAN
device and action names. `scripts/sync_avclan_enums.py` reconciles the firmware's C++
`Device` / `Action` enums (and every reference under `src/`) against them, matching by value
so renamed values are propagated. It runs as a pre-commit hook — the top-level CMake
configure step points `core.hooksPath` at `.githooks/`, so `cmake --preset …` activates it
automatically (opt out with `-DINSTALL_GIT_HOOKS=OFF`; `git commit --no-verify` bypasses one
commit). The hook only reports drift; run `scripts/sync_avclan_enums.py --fix` to apply, and
`--lint` to check that the dissector's own names are valid identifiers.

# License

The firmware for this project is licensed under the [GNU
GPLv3](https://www.gnu.org/licenses/gpl-3.0.html). The AVR-Attiny3216 hardware target
depends on a vendored [MIT](https://spdx.org/licenses/MIT) licensed [UART
library](https://github.com/jnk0le/AVR-UART-lib), and the
[MPL-2.0](https://www.mozilla.org/MPL/2.0/) licensed
[avr-libstdcpp](https://github.com/modm-io/avr-libstdcpp/) C++ STL subset. The hardware is
licensed under the [Solderpad Hardware License
v2.1](http://solderpad.org/licenses/SHL-2.1/), a wraparound license to the [Apache License
2.0](https://apache.org/licenses/LICENSE-2.0.txt).


