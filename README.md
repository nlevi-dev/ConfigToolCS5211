# CS5211 Config Tool

An unofficial editor for 8 KiB EEPROM images used by the CS5211 eDP-to-LVDS bridge. The editor saves a file that you can write with a separate EEPROM programmer.

This C++17 and Qt 5 port is based on the original Windows utility,
**CS5211 E2PROM Generation Tool V2.6**. It provides an English interface
on Linux and Windows.

## Attribution and licensing

[ASL Xiamen Technology Co., Ltd.](https://www.asl-tek.com/en/article/21/23.html)
lists the CS5211 in its catalogue. The chip documentation also uses the
Capstone name. This project has no affiliation with ASL or Capstone.

[MIT-0](LICENSE) covers only Levente Zsolt Nagy’s original contributions.
It grants no right to redistribute or sublicense protected material from
the vendor utility. See [NOTICE](NOTICE) for attribution and copyright details.

Both builds use Qt 5 under [LGPLv3](LICENSES/LGPL-3.0.txt), which
incorporates [GPLv3](LICENSES/GPL-3.0.txt).
Linux uses shared Qt libraries. Windows links Qt statically. To relink
the Windows application with a modified Qt build, install it for
`x64-windows-static` and rebuild in a fresh directory.

## Features

- Import and export the 8 KiB EEPROM binary (`.bin`)
- Edit the **EDID block** for each of the 16 panel slots (GPIO[3:0] index): resolution presets, timing parameters, manufacturer info, sync polarity, colour depth, gamma
- Edit **per-panel LVDS output config**: port count, colour depth, data format (SPWG/OpenLDI), channel mapping, P/N swap, power-down per channel, signal polarity inversions, output swing and VCOM
- Edit **chip-global config** shared by all 16 panels: eDP link speed and lane count, PWM mode and duty cycle, power sequencing timings (T2/T3/T4/T5/T7), spread spectrum clock (SSC), LVDS slew rate, clock source
- "All panels identical" mode — replicates the selected panel's config to all 16 slots on save
- Optional MCU firmware import — splices new firmware into the blob while preserving the per-panel config table
- CRC-32 recomputed on save (IEEE 802.3 reflected poly with final bit reversal)
- Loads `Template-CS5211.bin` from the executable directory on startup if present

---

## EEPROM Binary Layout

| Region | Offset | Size | Description |
|---|---|---|---|
| EDID blocks | 0x0000 | 16 × 128 B | One 128-byte EDID per panel slot |
| OCM metadata | 0x0FFA–0x0FFF | 6 B | CRC-32 (4 B) + OCM length (2 B) |
| OCM preamble | 0x1000 | 16 B | Copied verbatim from firmware |
| Panel config table | 0x1010 | 16 × 16 B | Per-panel LVDS register values |
| Chip-global config | 0x1110 | 32 B | Link speed, PWM, timing, SSC, slew, firmware version |
| MCU firmware | 0x1130 + | variable | Remaining OCM firmware code |

### Starting image

Supply an 8 KiB image you have permission to use. Keep an untouched backup
before editing. Open the image manually or put it next to the executable
as `Template-CS5211.bin` to load it at startup. The repository excludes
firmware and template files. Saved images can contain the firmware from
your input, so check your rights before sharing them.

## Building

### Prerequisites

- CMake ≥ 3.16
- Qt 5 (Widgets module)
- A C++17-capable compiler

### Linux

**Build dependencies**

```sh
sudo apt install cmake qtbase5-dev
```

**Runtime dependency**

```sh
sudo apt-get install libqt5widgets5
```

**Build**

```sh
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### Windows

These commands assume vcpkg is installed at `C:\vcpkg`.

**Build dependencies**

```powershell
C:\vcpkg\vcpkg install "qt5[essentials]:x64-windows-static"
```

**Build**

```powershell
mkdir build
cd build
cmake .. -G "Visual Studio 18 2026" -A x64 -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static
cmake --build . --config Release
```

## Contact

For corrections or rights questions, [email the maintainer](mailto:nagyleventezsolt@gmail.com),
[contact me on LinkedIn](https://www.linkedin.com/in/nlevi-dev) or
[open an issue](https://github.com/nlevi-dev/ConfigToolCS5211/issues/new).
