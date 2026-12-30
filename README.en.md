<p align="center">
  <img src="imagens/banner.png" alt="Torqis" width="100%">
</p>

<p align="center">
  <a href="README.md">Português</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://github.com/rNx1337k/TorqisDiagnostics/releases/latest"><img src="https://img.shields.io/github/v/release/rNx1337k/TorqisDiagnostics?label=version&color=3D7BFF&style=flat-square" alt="Version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1526?style=flat-square&logo=windows" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/status-beta-E8343A?style=flat-square" alt="Status: beta">
  <a href="https://www.instagram.com/torqis.pt/"><img src="https://img.shields.io/badge/Instagram-@torqis.pt-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram @torqis.pt"></a>
</p>

<p align="center">
  <b>Diagnostic software for VW Group workshops</b> — Volkswagen, Audi, Seat and Škoda.<br>
  Reads and clears faults, shows live values, codes and adapts control modules and makes the report for the
  customer.
</p>

<p align="center">
  <a href="https://github.com/rNx1337k/TorqisDiagnostics/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-2F5BFF?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
</p>

<p align="center">
  <img src="imagens/02_autoscan_en.png" alt="Torqis Auto-Scan" width="90%">
</p>

---

## Install

1. Open the [latest release](https://github.com/rNx1337k/TorqisDiagnostics/releases/latest) page and, under
   **Assets**, download **`Setup_Torqis_<version>.exe`**.
2. Open the file and follow the installer. It adds Start menu and desktop shortcuts.

> [!NOTE]
> The first time, Windows may show *"Windows protected your PC"*: click **More info → Run anyway**.

Rather not install? Download **`Torqis_<version>_portatil.zip`**, extract it anywhere (even a USB stick) and open
`Torqis.exe`. The `.sig` files are signatures the program uses to check its updates: you do not need them.

Once installed, Torqis **keeps itself up to date**: only versions signed by the publisher are installed.

## Getting started

1. Plug the cable into the PC and into the car's OBD socket, and switch the ignition on.
2. In **Options → Cable**, click **Detect cable**. Torqis finds the port and the type of cable.
3. Type the plate on **Home** (it goes into the car's history) and run an **Auto-Scan**.
4. Open the control module with faults to see the diagnosis, the measuring values and the workshop functions.

No car nearby? **Home → Try without a car** opens the simulator, with made-up data that is always labelled as such.

## What it does

- **Auto-Scan** — reads every module and shows the faults of each one, with the most severe highlighted
- **Diagnostic assistant** — severity, likely causes and what to check for each fault
- **Live data** on gauges and charts, with guided tests for TDI engines
- **Workshop functions** — basic settings, adaptation, coding, login, output tests and service reminder reset.
  Every saved value is read back and the original is kept so it can be restored
- **OBD-II / EOBD for any make** — faults, inspection readiness and engine values
- **Customer reports** with the workshop logo, as PDF or printed
- **Diagnostics and customer history**, searchable by plate, VIN or customer
- **Built-in simulator** to try everything without a car
- In **Portuguese** and **English**

| | |
|---|---|
| <img src="imagens/01_home_en.png" alt="Home"> | <img src="imagens/03_faults_en.png" alt="Faults and diagnostic assistant"> |
| <img src="imagens/04_live_data_en.png" alt="Live data"> | <img src="imagens/05_obd_en.png" alt="OBD-II for any make"> |

## Which cars

| Car | What Torqis does |
|---|---|
| **VW, Audi, Seat and Škoda up to about 2005** — e.g. Golf IV, Passat B5, Audi A3 8L, Leon 1M, Octavia I | Full diagnostics, with coding and adaptation |
| **VW, Audi, Seat and Škoda from about 2004 to 2012** — e.g. Golf V and VI, Audi A3 8P, Passat B6, Octavia II | Faults and values of every module; coding and adaptation on the ones Torqis recognises |
| **VW, Audi, Seat and Škoda from about 2013** | Engine and gearbox only, over OBD-II. The other modules are not supported yet |
| **Any make** (petrol from 2001, diesel from 2004) | Faults, inspection readiness and engine values, over OBD-II |

## What you need

- A PC with **Windows 10 or Windows 11 (64-bit)**
- A diagnostic cable:

| Cable | For |
|---|---|
| **KKL 409.1 cable with an FTDI chip** (USB) | VW, Audi, Seat and Škoda up to about 2005 (K-line) |
| **OBDLink EX** (USB) | VW Group with CAN, from about 2004 to 2012, and OBD-II for any make |
| **J2534 interface** (e.g. Scanmatik 2 PRO) | VW Group up to about 2012 (KWP2000 and CAN) and OBD-II. The oldest modules (KW1281) need the KKL cable |
| **ELM327 adapter** (USB or Bluetooth) | OBD-II only: engine faults and values for any make |

Closed cables of other programs (for example VCDS HEX, Autocom, Delphi) do not work: Torqis recognises them and
explains why. Not sure which cable fits your car? Send the make, model and year on
[Instagram](https://www.instagram.com/torqis.pt/).

## Licence

The first **14 days** are a trial with everything unlocked. After that, without a licence, the program switches to
**demo mode**: it connects to the car, identifies the modules and says which ones have faults, but shows only part
of the faults and values and does not change anything on the car. OBD-II reading and the simulator stay unlimited.

To get a licence: open **Options → Licence**, copy **This PC's ID** and send it in a message on
[Instagram @torqis.pt](https://www.instagram.com/torqis.pt/). Paste the key you receive and click
**Activate licence**. Activation does not need the internet.

## FAQ

<details>
<summary><b>Does it need the internet?</b></summary>

No. Diagnosis and licence activation work offline. With the internet, the program looks for new versions when it
starts.
</details>

<details>
<summary><b>Where is customer data kept?</b></summary>

On the PC itself. The history, the reports and customer details are not sent anywhere.
</details>

<details>
<summary><b>Does it work with other makes?</b></summary>

With an ELM327 adapter it reads engine faults and values of any make over OBD-II. The full functions (every
control module, coding, adaptation) are for Volkswagen, Audi, Seat and Škoda.
</details>

<details>
<summary><b>Windows or the antivirus warns when opening it. Is it safe?</b></summary>

The warning shows because the program is new and does not yet have a code signature Windows recognises. Always
download from this page: automatic updates only install versions signed by the publisher.
</details>

<details>
<summary><b>The cable is not found.</b></summary>

In **Options → Cable**, click **Detect cable** with the cable plugged in and the ignition on. For a Bluetooth
adapter, pair it first in the Windows settings (the code is usually 1234 or 0000). **Test car connection** shows
step by step how far the connection gets.
</details>

## Status

Torqis is in **beta**. Every function is tested with the built-in simulator, and fault reading was checked against real
data from an Audi A3 8L. **It has not been confirmed on real cars yet**: talk to us before buying a cable or a licence.
Simulated results are always labelled as such.

## Contact

Questions, licences, or a workshop that wants to try Torqis on real cars:
**[Instagram @torqis.pt](https://www.instagram.com/torqis.pt/)**.

---

<sub>Copyright © 2026. All rights reserved. Proprietary software: it may not be copied, modified or redistributed
without written permission. VW, Audi, Seat and Škoda are trademarks of their respective owners; Torqis is an
independent product and is not affiliated with Volkswagen AG.</sub>
