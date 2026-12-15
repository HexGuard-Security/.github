<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HexGuard-Security/hexguard-brand/main/logo/svg/hexguard-lockup-horizontal-color-on-dark.svg">
    <img src="https://raw.githubusercontent.com/HexGuard-Security/hexguard-brand/main/logo/svg/hexguard-lockup-horizontal-color-on-light.svg" alt="HEXGUARD Security" width="440">
  </picture>
</p>

<p align="center"><b>Hardware · Firmware · Product Security</b></p>

<p align="center">
  <a href="https://hwdojo.com">hwdojo.com</a> ·
  <a href="https://hexguard.net">hexguard.net</a> ·
  <a href="https://x.com/hexguardsec">X</a> ·
  <a href="https://www.linkedin.com/company/hexguardsec">LinkedIn</a> ·
  <a href="https://www.youtube.com/@hexguardsec">YouTube</a> ·
  <a href="https://www.instagram.com/hexguardsec">Instagram</a> ·
  <a href="https://www.facebook.com/hexguardsec">Facebook</a>
</p>

---

HexGuard Security teaches and researches hardware security in the open: the boards, chips, debug ports and firmware inside everyday products. We build **HWDOJO**, a place to learn hardware hacking on real firmware without buying a single tool, and the open hardware and tools that go with it.

## HWDOJO: the hardware hacker's workbench

<p>
  <a href="https://hwdojo.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HexGuard-Security/hwdojo-brand/main/logo/svg/hwdojo-lockup-horizontal-color-on-dark.svg">
      <img src="https://raw.githubusercontent.com/HexGuard-Security/hwdojo-brand/main/logo/svg/hwdojo-lockup-horizontal-color-on-light.svg" alt="HWDOJO" width="300">
    </picture>
  </a>
</p>

Open a real board in your browser, and learn to take it apart.

| 20 | 107 | 20 | 0 |
|:-:|:-:|:-:|:-:|
| Paths | Lessons | Hands-on labs | Things to install |

- **Paths** take you from your first multimeter reading through wired interfaces, PCB reverse engineering, memory chips (EEPROM to eMMC) and firmware analysis. Each path ends in checkpoints.
- **Labs** run on **the Bench**, an emulated board running the device's real firmware, with a UART adapter, multimeter, logic analyzer, SWD probe, SPI flash programmer, I²C adapter and CAN adapter. Targets include an IP camera, a home router, a smart plug, a thermostat, a door keypad and a door-lock controller.
- **Certified Hardware Hacker (CHH):** every lesson and lab you finish counts towards it.
- **Free to start:** every path, lesson, glossary entry and article is free, as are the first two labs: *Blink and serial* and *Find and talk to a UART console*.

<p><a href="https://hwdojo.com/paths/getting-started"><b>Start learning →</b></a></p>

## Research

We design hardware for the HWDOJO bench and publish it openly, down to the pin map, in the [HWDOJO Arsenal](https://hwdojo.com/arsenal). More on [hexguard.net/research](https://hexguard.net/research/).

**[SHURIKEN Mk.I](https://hwdojo.com/arsenal/shuriken-mk1)** is a credit-card-sized multi-tool for radio and hardware exploration: ESP32-S3 with Sub-GHz (CC1101), LoRa (SX1262), NFC (ST25R3916), 2.4 GHz (nRF24L01+), IR, USB-C and microSD on a 4-layer, 54 × 85.6 mm board. **Status: in development.** The first boards are at the fab and the firmware is being written. [Source →](https://github.com/seedon198/Shuriken-MKI)

On the drawing board:

- **Fault-injection glitcher:** a standalone voltage glitcher you drive from your browser over its own Wi-Fi.
- **Dojo Probe:** one USB probe for the wired Paths: UART at 1.8, 3.3 or 5 V, plus SWD, SPI and I²C.
- **Practice targets:** the boards from the Bench, built for real, from a door lock to a CAN sensor node. They run the same firmware as their Labs.

Open-source projects:

| Project | What it is |
|---|---|
| [Farsight](https://github.com/seedon198/Farsight) | A fast, modular reconnaissance and threat-intelligence framework, for the command line and the browser |
| [Magnetite](https://github.com/seedon198/magnetite) | A hardened, capability-based x86-64 microkernel, written from scratch in Rust |
| [Hardware Hacking Starter Pack](https://github.com/seedon198/Hardware-Hacking-Starter-Pack) | A free guide to hardware security, from first principles to advanced techniques |
| [DroneSec Resources](https://github.com/seedon198/DroneSec-Resources) | A curated collection of resources for learning drone and UAV security |

## HW101

[HW101](https://hw101.me) is the hardware hacking community we help run. It started as the Hardware Hacking Village at Seasides, with villages, badges and games at conferences.

## Repositories

| Repository | What's in it |
|---|---|
| [`hwdojo`](https://github.com/HexGuard-Security/hwdojo) | Source code for [hwdojo.com](https://hwdojo.com) |
| [`hwdojo-brand`](https://github.com/HexGuard-Security/hwdojo-brand) | HWDOJO logos, favicons, social images, guidelines and design tokens |
| [`hexguard`](https://github.com/HexGuard-Security/hexguard) | Source code for [hexguard.net](https://hexguard.net) |
| [`hexguard-brand`](https://github.com/HexGuard-Security/hexguard-brand) | HEXGUARD logos, favicons, social images, guidelines and design tokens |
| [`hw101`](https://github.com/HexGuard-Security/hw101) | Source code for [hw101.me](https://hw101.me) |
| [`hw101-brand`](https://github.com/HexGuard-Security/hw101-brand) | HW101 logos, guidelines and design tokens |

## Responsible disclosure

Found a security issue in hexguard.net, hwdojo.com or one of our open-source projects? Email **security [at] hexguard.net** with a short, clear subject line rather than opening a public issue. Details are on [hexguard.net/contact](https://hexguard.net/contact/#security).
