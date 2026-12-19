## Hi 👋, I'm Ronan Mingon

**Embedded & hardware engineer** — PCB → firmware → cloud.
I design boards in KiCad, write the firmware that runs on them and build the software around them. Lately: drones, UWB positioning, GNSS integrity and brushless motor control on RISC-V.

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
      Single-chip brushless ESC on the WCH CH32M007 (RISC-V + integrated 48 V gate driver). Sensorless control, motor auto-tuning, hardware over-current break, experimental FOC. 🛒 <a href="https://www.tindie.com/products/rmingon/cogless-single-chip-open-source-brushless-esc/">Available on Tindie</a>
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
      A quadcopter that locates itself to ~10 cm indoors without GPS: ESP32 + DW1000 time-of-flight ranging, self-surveying anchors, 3D web interface.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/Falcon-Edge"><img src="https://raw.githubusercontent.com/rmingon/Falcon-Edge/main/light.png" alt="Falcon-Edge" width="100%"></a>
      <b><a href="https://github.com/rmingon/Falcon-Edge">Falcon-Edge</a></b><br>
      3D-printable flying wing with a custom ESP32 flight computer: IMU, baro, GNSS, LoRa telemetry. 400 g airframe.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/PickOMatic-V2"><img src="https://raw.githubusercontent.com/rmingon/PickOMatic-V2/main/3d.png" alt="PickOMatic V2" width="100%"></a>
      <b><a href="https://github.com/rmingon/PickOMatic-V2">PickOMatic V2</a></b><br>
      Pick-and-place motion controller on a CH32V317 RISC-V with native Ethernet, 7 stepper channels, and a <a href="https://github.com/rmingon/grblHAL-CH32V31x">grblHAL port</a> in progress.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/rmingon/i2c-over-rj45"><img src="https://raw.githubusercontent.com/rmingon/i2c-over-rj45/main/3d.png" alt="i2c-over-rj45" width="100%"></a>
      <b><a href="https://github.com/rmingon/i2c-over-rj45">i2c-over-rj45</a></b><br>
      Differential I2C extender on the PCA9615: a transparent I2C bus over Cat5e, tested to 100 m.
    </td>
  </tr>
</table>

📝 Write-ups on Hackster: [Cogless](https://www.hackster.io/ronanmingon69550/cogless-a-single-chip-open-source-brushless-esc-80a5ec) · [EchoGuard-8](https://www.hackster.io/ronanmingon69550/echoguard-8-eight-gnss-receivers-one-trusted-position-db5935) · [drone-uwb](https://www.hackster.io/ronanmingon69550/drone-uwb-indoor-drone-positioning-to-10-cm-without-gps-bf5f72)

## 🛠️ What I do

- **Hardware** — custom PCBs in KiCad around ESP32-S3, STM32 and CH32V, from prototype to production runs (JLCPCB/LCSC)
- **Firmware** — ESP-IDF, FreeRTOS, bare-metal STM32 and WCH RISC-V; RS485, CAN, 1-Wire, I²C, MQTT, LoRa; Kalman/EKF filtering, UWB positioning, BLDC control
- **Software** — Node.js, NestJS, TypeScript, Vue, React, MongoDB, GraphQL, Docker, Azure, CI/CD

10+ years building products end to end: at MonCasierFrais I own the whole stack, from the locker controller boards to the customer-facing apps.

## 🌱 Currently learning

Rust 🦀 · field-oriented control

## 📫 Get in touch

Embedded, drone or IoT project in mind? → [rmingondev@gmail.com](mailto:rmingondev@gmail.com) · [Discord](https://discord.gg/swgk5KnYTc)
