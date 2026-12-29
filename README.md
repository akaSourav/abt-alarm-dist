<div align="center">

# ABT Alarm

**Spoken schedule, frequency and deviation alarms for ABT-regime power stations.**

ABT Alarm watches the Grid-India WBES schedule and your plant's own meters around the clock,
and *says out loud* what the control room needs to hear: before a ramp, when the schedule
changes, when the frequency or the deviation goes out of band, and when data stops arriving.

[![Latest release](https://img.shields.io/github/v/release/akaSourav/abt-alarm-dist?label=latest&style=for-the-badge&color=0f6cbd)](https://github.com/akaSourav/abt-alarm-dist/releases/latest)
[![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=for-the-badge&logo=windows11&logoColor=white)](#requirements)
[![Open issues](https://img.shields.io/github/issues/akaSourav/abt-alarm-dist?label=issues&style=for-the-badge&color=6b7280)](https://github.com/akaSourav/abt-alarm-dist/issues)

[**Download**](https://github.com/akaSourav/abt-alarm-dist/releases/latest) ·
[**Install**](#install) ·
[**What it announces**](#what-it-announces) ·
[**Report a problem**](https://github.com/akaSourav/abt-alarm-dist/issues/new/choose)

</div>

---

## Why

Every 15-minute block, the schedule an ABT station must follow can change, and missing a
ramp or drifting off schedule costs real money. The numbers live on a website and on meter
screens, and someone has to keep watching them through every night shift.

ABT Alarm does the watching. It runs quietly in the system tray and speaks only when
something needs attention, in a clear, natural voice that runs entirely on the PC.

## What it announces

| Alarm | When it speaks |
|---|---|
| **Ramp up / Ramp down** | Ahead of the next block, when its schedule differs from the current one: *"Ramp up! 400 Megawatt."* |
| **Current block changed** | A revision changes the schedule of the block you are already in. |
| **Revision not received** | The block's revision hasn't arrived from WBES near the end of the block. |
| **Frequency high / low** | Grid frequency leaves the band you set. |
| **Deviation alert** | Export is drifting away from the net schedule, judged against the predicted block-average frequency. |
| **Metering server** | The plant's metering server has stopped answering for half a block. |
| **Backup source mismatch** | WBES and the backup schedule source disagree on the same revision. |

Every message, and how many times it repeats, can be changed in **Settings**. Every alarm is
also shown as a Windows notification, so a muted speaker still leaves a trace on screen.

## The dashboard

One glance shows where the station stands in the current block:

| Tile | Shows |
|---|---|
| **Block** · **Revision** | The current block (1 to 96) and the WBES revision in force |
| **Current SG** · **Next SG** | This block's and the next block's schedule |
| **Frequency** · **Pred. Avg** | Live grid frequency and the forecast block-average frequency |
| **Inst. Export** · **Avg Export** | Live and block-average export from the plant's meters |
| **Inst AGC** · **Avg AGC** | The AGC component |
| **Net SG** · **Deviation** | Schedule plus AGC, and how far export is from it |

## Highlights

- 🔊 **A natural voice that runs on the PC.** The built-in neural voice runs locally: no cloud,
  no internet needed to speak. If it ever fails, Windows' own voice takes over automatically,
  so an alarm is never lost.
- 🏭 **Speaks plant language.** ABT, DAM, TAM, AMR, NERLDC and the rest are read the way
  operators say them, and a frequency like 50.05 is read as *"fifty point zero five"*.
- 🔁 **Built to run 24/7.** It starts with Windows, lives in the tray, recovers from network
  drops, and restarts itself if anything ever hangs.
- ⏱️ **On the exact block boundary.** Its clock is synchronised to network time, so
  announcements land on the block, not a minute late.
- 🛡️ **Resilient data.** It takes live WBES push updates, with regular polling as a safety
  net, and an optional backup schedule source that is cross-checked against WBES.
- 🔄 **Updates itself.** A new version is offered in the app as soon as it is published here.
- 🎛️ **Native and simple.** The Windows 11 Fluent look, following your light or dark theme.

## Install

1. Download **`ABT-Alarm-msix-x64.zip`** from the
   [latest release](https://github.com/akaSourav/abt-alarm-dist/releases/latest).
2. Extract the zip.
3. In the extracted folder, right-click **`Add-AppDevPackage.ps1`** and choose
   **Run with PowerShell**, then follow the prompts.

   The script trusts the package's signing certificate (the first time only) and installs the
   app. Windows may ask for administrator permission for the certificate step.
4. Start **ABT Alarm** from the Start menu, sign in with your WBES account, and pick your
   region and utility.

> [!TIP]
> Already installed? You don't need to do this again. The app tells you when a new version
> is out, and installs it from **Settings → Application updates**.

<details>
<summary><b>Installing by hand (PowerShell)</b></summary>

```powershell
# 1. Trust the certificate (run PowerShell as Administrator):
Import-Certificate -FilePath .\ABT-Alarm.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople

# 2. Install the package (use the .msix file name in the folder):
Add-AppxPackage -Path ".\ABT Alarm_<version>_x64.msix"
```

</details>

## Requirements

- Windows 10 (version 1809 or later) or Windows 11, 64-bit
- A Grid-India WBES account for your utility
- Network access to WBES, and to the plant's metering server for the frequency, export and AGC tiles
- Speakers loud enough for the control room

Everything else, including the .NET runtime and the voice, comes inside the package.

## Your data stays on the PC

Your WBES password is kept in the Windows Credential Locker, the secure store Windows uses for
its own passwords. Schedules, meter readings, the frequency history and the logs stay on the
PC. The app talks only to WBES, your plant's own servers, the network time server you choose,
and this page, to check for updates.

## Problems and ideas

Something not right, or an idea that would make the alarms more useful?
**[Open an issue](https://github.com/akaSourav/abt-alarm-dist/issues/new/choose).**
It helps to include the app version (**Settings → About**) and, for a problem, the log file
from **Settings → App logs → Open folder**.

## Credits

ABT Alarm is developed by **Sourav Bagchi** (NTPC).
© 2026 Sourav Bagchi. All rights reserved.

The voice is **tiny-voca-english** by oddadmix, with the dizione phonemizer by
Muhammed Nazeem (Apache License 2.0); pronunciations come from the CMU Pronouncing Dictionary
(© Carnegie Mellon University, BSD-style licence), and it runs on **ONNX Runtime** by
Microsoft (MIT License).

This repository publishes the app's releases. The source code is kept privately.
