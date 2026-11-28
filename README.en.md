<div align="center">

# VERIDEO Camera Health Monitoring

**Verifies every day, automatically, that your security cameras really work.**

[Türkçe](README.md) · Version 1.12.0 · Windows

</div>

---

## Overview

A security camera can show as "online" in the recording system while its view has turned, gone blurry or been covered. Its clock may have drifted, or the recorder may have stopped recording it. These problems are usually noticed only after an incident, when someone looks at the footage.

VERIDEO checks the cameras automatically, all day. It finds these problems before an incident does and shows them on one screen, in plain language.

> **In the field:** Used every day since September 2026 at a large manufacturing site, on hundreds of cameras from different manufacturers.

### Product video

[![VERIDEO product film](docs/tanitim-onizleme.gif)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/tanitim/verideo-tanitim.mp4)

▶ [Watch the film (2:58)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/tanitim/verideo-tanitim.mp4) · [Short cut (1:07)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/tanitim/verideo-tanitim-60sn.mp4)

![Dashboard](docs/panel.png)

<sub>The screenshots were made with sample data.</sub>

---

## Highlights

- **Six separate checks:** network, live stream, image health, clock, recording and recorders.
- **It really looks at the image:** each camera is compared with its own healthy view. An open port alone does not count as "working".
- **Brand-independent:** works through ONVIF, RTSP, Axis VAPIX and i-PRO interfaces.
- **Connects to cameras only to read.** The single exception is clock correction, which the user switches on and which stays within set limits.
- **Sends no data outside.** No internet or cloud connection is needed; it runs inside the organisation's network.

---

## Checks

| Check | What is verified |
|---|---|
| **Network** | Does the camera answer (ping and the web/RTSP port), and how long did each outage last. |
| **Live stream** | Can a real video frame be pulled from the camera. |
| **Image health** | Field-of-view change, loss of focus, full or partial obstruction, frozen image, too dark or too bright. Night images are judged separately. |
| **Clock** | The camera clock is compared with the server and an alert is raised past the limit. On Axis, Hikvision, Dahua and Uniview cameras the clock can also be corrected automatically (switched on per brand, off by default). The time zone and network settings are never touched. |
| **Recording** | Is the recorder really recording the camera, and how many days of archive are kept against the target. Nx Witness and DW Spectrum servers are supported. |
| **Recorders and servers** | Ping and clock offset. With the optional Windows agent: disk usage, disk errors and the state of the recording service. |

---

## TV mode for the control room

A display-only page made for the wall screen. Overall health, problem types and image alerts refresh every 30 seconds.

![TV mode](docs/tv-modu.png)

---

## Reviewing image alerts

Every image alert is shown with the healthy reference, the moment of the alert and the latest check. The operator marks it as "Correct detection" or "False alarm". A finding marked as a false alarm does not raise the same alert again on that camera.

![Image health alert](docs/goruntu-uyarisi.png)

---

## Other features

- **Event log and reports:** event history, Excel reports, site and group tree.
- **Maintenance and known-issue marking:** alerts of a marked camera are silenced.
- **Adding cameras:** bulk add through a network scan (ONVIF), CSV export, live view.
- **User roles:** administrator, operator and viewer.
- **Backup:** a database backup every night; the last 7 are kept.
- **Interface language:** Turkish and English.

---

## Architecture

- The program runs as a **Windows service** and starts with the computer.
- The dashboard opens in a browser or in the **desktop app**. Other computers get the desktop app only.
- An optional small **Windows agent** can be installed on recording servers. It only sends information and takes no commands.
- Installation is done with a single setup program. The program and its database are in the same package.

**Requirements**

- 64-bit Windows 10 (1809 or later), Windows 11, or Windows Server 2019 or later.
- Microsoft Edge WebView2 for the desktop app. It is usually present on Windows 10 and 11. Without it, the dashboard can be used in a browser.

---

## Security

- **Camera passwords** are stored encrypted (AES-GCM) in the database. The key exists only on that computer.
- **The dashboard** requires sign-in; sign-in attempts are limited.
- **Permissions:** settings, users, backups, licensing and network access are open to administrators only.
- **Network access** is off by default; the program opens only on its own computer. When it is switched on, connections use https and the firewall allows the local network only.
- **Recommendation:** connect the program to your cameras with a view-only user account.

---

## Known limitations

- **Recording checks** currently run only on Nx Witness and DW Spectrum servers. Other recorders get ping and clock checks.
- **The Windows agent** does not support Windows Server 2008 R2 and 2012 yet.
- **Image health:** the false alarm rate depends on the site and the camera. Operator reviews lower it over time.

---

## Trial and contact

⬇ **[Download the trial (VERIDEO 1.12.0, Windows, 272 MB)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/v1.12.0/VERIDEO-Kurulum.exe)**

Free for 30 days with every camera after installation. The setup program is not code-signed yet, so Windows SmartScreen may warn on first start: "More info" › "Run anyway".

VERIDEO is a closed-source product; its source code is not in this repository. For licensing, installation support or custom development for your organisation, please get in touch.

- Email: arasozek@gmail.com
- GitHub: [arasozek-gif](https://github.com/arasozek-gif)

Terms of use: [LICENSE.md](LICENSE.md)

---

<sub>Axis, Hikvision, Dahua, Uniview, i-PRO, Nx Witness, DW Spectrum, Windows and WebView2 are trademarks of their respective owners. VERIDEO is not affiliated with or endorsed by any of these companies.</sub>
