## Hi 👋, I'm Ronan Mingon

**Embedded & hardware engineer** — PCB → firmware → cloud.
I take a product from schematic to shipped: boards in KiCad, the firmware that runs on them and the software around them. Lately: drones, UWB positioning, GNSS integrity and brushless motor control on RISC-V.

Hardware & full-stack lead at **[MonCasierFrais](https://moncasierfrais.fr)** (connected refrigerated lockers) and freelance under **EDEV-CONNECT**. Based near Lyon, France 🇫🇷.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/%F0%9F%A4%96-ronan-mingon-71450464/)
[![Hackaday.io](https://img.shields.io/badge/Hackaday.io-1A1A1A?style=for-the-badge&logo=hackaday&logoColor=white)](https://hackaday.io/hacker/1631230)
[![Hackster](https://img.shields.io/badge/Hackster.io-2E9FE6?style=for-the-badge)](https://www.hackster.io/ronanmingon69550)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@RonanMINGON)
[![Malt](https://img.shields.io/badge/Malt-FC5757?style=for-the-badge)](https://www.malt.fr/profile/ronanmingon)
[![Thingiverse](https://img.shields.io/badge/Thingiverse-196EF0?style=for-the-badge&logo=thingiverse&logoColor=white)](https://www.thingiverse.com/rmingon/designs)
[![MakerWorld](https://img.shields.io/badge/MakerWorld-00AE42?style=for-the-badge&logo=bambulab&logoColor=white)](https://makerworld.com/en/@bigfoot69100)

## 🚀 Featured open hardware

Cogless and EchoGuard-8 are [certified open source hardware](https://certification.oshwa.org/list.html) by the Open Source Hardware Association (OSHWA).

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/Cogless"><img src="https://raw.githubusercontent.com/rmingon/Cogless/main/photo.jpg" alt="Cogless" width="100%"></a>
      <b><a href="https://github.com/rmingon/Cogless">Cogless</a></b><br>
      A complete brushless ESC with a single IC: the WCH CH32M007, RISC-V core and 48 V gate driver on one die. Sensorless control, motor auto-tuning, hardware over-current break, and three firmwares: six-step, FOC and an AM32 port. 🛒 <a href="https://www.tindie.com/products/rmingon/cogless-single-chip-open-source-brushless-esc/">Available on Tindie</a>
      <br><a href="https://certification.oshwa.org/fr000033.html"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rmingon/Cogless/main/docs/oshwa-certification-FR000033-white.svg"><img src="https://raw.githubusercontent.com/rmingon/Cogless/main/docs/oshwa-certification-FR000033.svg" alt="Certified open source hardware, OSHWA UID FR000033" height="28"></picture></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/EchoGuard-8"><img src="https://raw.githubusercontent.com/rmingon/EchoGuard-8/main/prototype-board.jpg" alt="EchoGuard-8" width="100%"></a>
      <b><a href="https://github.com/rmingon/EchoGuard-8">EchoGuard-8</a></b><br>
      Eight GNSS receivers on one board, cross-checked every epoch on an STM32 + FreeRTOS. Outlier rejection, per-receiver health and an interference flag over SPI.
      <br><a href="https://certification.oshwa.org/fr000034.html"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rmingon/EchoGuard-8/main/docs/oshwa-certification-FR000034-white.svg"><img src="https://raw.githubusercontent.com/rmingon/EchoGuard-8/main/docs/oshwa-certification-FR000034.svg" alt="Certified open source hardware, OSHWA UID FR000034" height="28"></picture></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/drone-uwb"><img src="assets/drone-uwb.jpg" alt="drone-uwb quadcopter on its 2S board" width="100%"></a>
      <b><a href="https://github.com/rmingon/drone-uwb">drone-uwb</a></b><br>
      A quadcopter that holds its place indoors without GPS, from UWB anchors that survey themselves. First held hops stayed within 16 cm for 3 s, against more than 60 cm without. ESP32 + DW1000, 3D web interface.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/risc-cluster"><img src="https://raw.githubusercontent.com/rmingon/risc-cluster/main/3d.png" alt="risc-cluster" width="100%"></a>
      <b><a href="https://github.com/rmingon/risc-cluster">risc-cluster</a></b><br>
      A computing cluster on one board, designed for 25 RISC-V microcontrollers: an Ethernet master hands out work to up to 24 workers. The demo renders the Mandelbrot set live in your browser.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/PickOMatic-V2"><img src="https://raw.githubusercontent.com/rmingon/PickOMatic-V2/main/3d.png" alt="PickOMatic V2" width="100%"></a>
      <b><a href="https://github.com/rmingon/PickOMatic-V2">PickOMatic V2</a></b><br>
      Pick-and-place motion controller on a CH32V317 RISC-V with native Ethernet, 7 stepper channels, and a <a href="https://github.com/rmingon/grblHAL-CH32V31x">grblHAL port</a> in progress.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/Falcon-Edge"><img src="https://raw.githubusercontent.com/rmingon/Falcon-Edge/main/light.png" alt="Falcon-Edge" width="100%"></a>
      <b><a href="https://github.com/rmingon/Falcon-Edge">Falcon-Edge</a></b><br>
      A 400 g flying wing designed around its own ESP32 flight computer: IMU, barometer, GNSS, LoRa telemetry, and a FreeRTOS firmware with elevon mixing.
    </td>
  </tr>
</table>

**More boards and tools:** [i2c-over-rj45](https://github.com/rmingon/i2c-over-rj45), I²C over 100 m of Cat5e · [WireNode](https://github.com/rmingon/WireNode), wired I/O for Home Assistant · [LensNode](https://github.com/rmingon/LensNode), a camera for pick-and-place machines · [luks-hwid](https://github.com/rmingon/luks-hwid), LUKS unlocking from a hardware fingerprint, in Rust

📝 Write-ups on Hackster: [Cogless](https://www.hackster.io/ronanmingon69550/cogless-a-single-chip-open-source-brushless-esc-80a5ec) · [EchoGuard-8](https://www.hackster.io/ronanmingon69550/echoguard-8-eight-gnss-receivers-one-trusted-position-db5935) · [drone-uwb](https://www.hackster.io/ronanmingon69550/drone-uwb-indoor-drone-positioning-to-10-cm-without-gps-bf5f72)

## 🤝 Open source beyond my own repos

- **[Ziegler](https://github.com/rmingon/Ziegler)**, PID auto-tuning in plain C, and **[EchoGuard8](https://github.com/rmingon/EchoGuard8-Library)**, the driver for my GNSS board: both listed in the [Arduino Library Registry](https://github.com/arduino/library-registry)
- **[AM32](https://github.com/am32-firmware/AM32)**: pull request open on the open source ESC firmware, which I ported to the CH32M007
- **[grblHAL](https://github.com/rmingon/grblHAL-CH32V31x)**: driver for the CH32V31x RISC-V family, in progress

## 🛠️ What I do

- **Hardware** — custom PCBs in KiCad around ESP32-S3, STM32 and CH32V, from prototype to production runs (JLCPCB/LCSC)
- **Firmware** — ESP-IDF, FreeRTOS, bare-metal STM32 and WCH RISC-V; RS485, CAN, 1-Wire, I²C, MQTT, LoRa; Kalman/EKF filtering, UWB positioning, BLDC control
- **Software** — Node.js, NestJS, TypeScript, Vue, React, MongoDB, GraphQL, Docker, Azure, CI/CD

10+ years building products end to end: at MonCasierFrais I own the whole stack, from the locker controller boards to the customer-facing apps.

## 📫 Get in touch

Embedded, drone or IoT project in mind? → [rmingondev@gmail.com](mailto:rmingondev@gmail.com) · [Discord](https://discord.gg/swgk5KnYTc)
