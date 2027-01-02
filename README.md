<div align="center">

# PilotPing

**See where you touched down and what affected your score.**
PilotPing logs your flight locally and lets you replay the approach in 3D.

**[⬇ Download for Windows (v2.0.7)](https://github.com/erencevikk/PilotPing/releases/download/v2.0.7/PilotPing-v2.0.7-Setup.exe)** · **[Portable ZIP](https://github.com/erencevikk/PilotPing/releases/download/v2.0.7/PilotPing-v2.0.7-Portable.zip)** · [Verify SHA-256](#verify-your-download) · [Release notes](https://github.com/erencevikk/PilotPing/releases/latest) · [Türkçe](#türkçe)

[![Latest release](https://img.shields.io/github/v/release/erencevikk/PilotPing?style=flat-square&label=Latest%20release)](https://github.com/erencevikk/PilotPing/releases/latest)

Windows 10/11 x64 · MSFS 2020/2024 · X-Plane 11/12 experimental · No account needed for local logging

![PilotPing landing report with the score and the touchdown point marked on the runway](docs/screenshots/v2/landing-proof.png)

![3D replay of the approach](docs/screenshots/v2/replay-3d.png)

</div>

## Quick start

1. Run **Setup.exe**, or extract the **portable ZIP** to its own folder and run `PilotPing.exe`. Keep the desktop app out of the Community folder.
2. Open PilotPing, start a flight in the simulator and check the connection status.
3. When the flight is complete, open its report from the logbook.

[Website](https://pilotping.app/en/) · [Download page](https://pilotping.app/en/download.html) · [Discord](https://discord.gg/j4GzN9q7Ty) · [Flightsim.to](https://flightsim.to/addon/119569/pilotping-ivao-vatsim-alerts-and-landing-analysis) · [YouTube](https://www.youtube.com/@eren_cevik) · [Report a bug](#report-a-problem)

## Contents

- [Landing analysis](#landing-analysis)
- [ATC and flight alerts](#atc-and-flight-alerts)
- [Logbook, career and passport](#logbook-career-and-passport)
- [Manage MSFS add-ons](#manage-msfs-add-ons)
- [Inside the simulator](#inside-the-simulator)
- [Planning your flight](#planning-your-flight)
- [The website](#the-website)
- [Install and update](#install-and-update)
- [Verify your download](#verify-your-download)
- [Privacy](#privacy)
- [Good to know](#good-to-know)
- [Report a problem](#report-a-problem)

## Landing analysis

Every landing is scored out of 100 on seven factors:

| Factor | Points |
|---|---|
| Peak G at impact | 25 |
| Vertical speed | 20 |
| Touchdown zone | 15 |
| Centerline | 10 |
| Nose alignment | 10 |
| Bank | 10 |
| Pitch | 10 |

Crosswind landings can earn a wind bonus. Bounces, off-centre or very hard touchdowns cost points.

- **Landing report** with a plain explanation of where points went, plus a landing coach.
- **Runway touchdown map** with threshold distance, centerline offset and the ideal touchdown zone.
- **3D approach replay**, also in 2D, with chase, tower and threshold cameras.
- **Approach and operations card** with stable gates at 1000 and 500 ft, flare, rollout, runway remaining and procedure alerts.

Want to try the numbers first? Use the [landing score calculator](https://pilotping.app/en/landing-analysis.html).

<details>
<summary>More landing screenshots</summary>

![Full flight report](docs/screenshots/v2/flight-report.png)
![Approach and operations card](docs/screenshots/v2/approach-ops.png)

</details>

## ATC and flight alerts

PilotPing can message you on **Telegram** or **Discord** when:

- a VATSIM or IVAO controller asks you to make contact, or you get a private message
- the autopilot disconnects or you deviate from your altitude
- a waypoint or top of descent is near
- your landing report is ready

You need vPilot for VATSIM or Altitude for IVAO. The [alert guide](https://pilotping.app/en/atc-alerts.html) covers the setup. Alerts are a reminder; you are still responsible for monitoring your frequency.

A movable Mini HUD and a streamer privacy mode are included.

## Logbook, career and passport

- **Automatic logbook** with route, time, aircraft and airports. A status line shows whether the flight is being recorded.
- **Cancel a flight** and undo it within 10 seconds. Archive unfinished flights and bring them back later.
- **12 Captain ranks** and **100+ medals**, plus separate VFR medals.
- **Pilot Room**, personal records, streaks, monthly and yearly summaries and a report card per aircraft.
- **Passport** with an offline world map, flags, continent stamps and ideas for your next flight.
- **Backup, restore and a PDF logbook.**

<details>
<summary>Career and passport screenshots</summary>

![Pilot Room](docs/screenshots/v2/pilot-room.png)
![Career overview](docs/screenshots/v2/career.png)
![Medals](docs/screenshots/v2/medals.png)
![Passport world map](docs/screenshots/v2/passport-map.png)
![Yearly summary](docs/screenshots/v2/wrapped.png)

</details>

## Manage MSFS add-ons

Review pending changes before you apply them. PilotPing can enable or disable links it manages and undo the last change. Physical folders and links created by other tools stay protected.

## Inside the simulator

An optional toolbar panel (MSFS 2020/2024) and EFB tablet app (MSFS 2024) show your live flight with approach gates, the landing report with a runway diagram, your plan and your career. PilotPing installs and removes these packages for you, separately from the desktop app. See the [EFB setup guide](https://pilotping.app/en/msfs-efb.html).

If MSFS started PilotPing, PilotPing also closes with the simulator. You can turn this off.

## Planning your flight

- Live **METAR / TAF** and **VATSIM ATC** coverage, with no API key needed.
- **SimBrief inside the app**, with a comparison between the plan and your flight.
- Detects installed **scenery and aircraft** and can suggest only what you own.
- **Pre-flight card**, daily challenge and route of the day.
- **Shadow flight**: follow a real airliner and compare both tracks.
- **VFR** briefing, curated airfields and pattern practice.

<details>
<summary>Planning screenshot</summary>

![Next flight and SimBrief](docs/screenshots/v2/next-flight.png)

</details>

## The website

[pilotping.app](https://pilotping.app/en/) is optional. With a free account you can share your profile, flights and medals, appear on the live map, and join group flights, events and clubs.

Signing up needs an e-mail address. You choose what is shared, and you can withdraw a flight or delete the account.

<details>
<summary>Website screenshots</summary>

![PilotPing home page](docs/screenshots/v2/web-home.png)
![PilotPing live flight radar](docs/screenshots/v2/web-live.png)

</details>

## Install and update

| I want to… | Choose |
|---|---|
| Install PilotPing for the first time | **Setup.exe** (recommended). Run it and follow the steps. |
| Use it without installing | **Portable ZIP**. Extract every file to its own folder and run `PilotPing.exe` there. |
| Update | Close PilotPing from the system tray, then get the current version of the package type you already use. |
| Use it in the cockpit | Set up the desktop app first, then add the optional [MSFS 2024 EFB](https://pilotping.app/en/msfs-efb.html). |

.NET 8, x64 `SimConnect.dll` and the vPilot plugin are included. The first-run wizard covers language, autostart, SimBrief and notifications. Updating keeps your settings and logbook.

The installer is not code-signed, so Windows SmartScreen may warn you.

## Verify your download

Run the line for your file in PowerShell:

```powershell
Get-FileHash .\PilotPing-v2.0.7-Setup.exe -Algorithm SHA256
Get-FileHash .\PilotPing-v2.0.7-Portable.zip -Algorithm SHA256
```

Compare the result with the line for the same file name in the SHA-256 list on the [release page](https://github.com/erencevikk/PilotPing/releases/tag/v2.0.7). This confirms that the file is intact. It is not a code signature.

These values are for the GitHub files. The Flightsim.to archive has a different file name and has not been matched against this list.

## Privacy

Your flight log stays on this PC by default. You choose whether to share flight summaries and career data. Optional online features use their respective services.

- **Website account:** flight summaries, career data and live position are separate choices.
- **Installed add-on airport codes:** sent to your account only if you allow it.
- **Anonymous usage counter:** off unless you turn it on.
- **Telegram and Discord alerts:** sent through the service you set up.

Details: [privacy](https://pilotping.app/en/privacy.html) · [terms](https://pilotping.app/en/terms.html).

## Good to know

- 2.0.7 passes its automated tests. The final build has **not had a complete test flight** in MSFS.
- X-Plane 11/12 support is experimental.
- Automatic pause before descent is experimental and off by default.
- PilotPing is for flight simulation only, not for real-world aviation.
- Available in 10 languages: English, Türkçe, Deutsch, Español, Français, Português (Brasil), Italiano, Polski, Русский, 简体中文.

## Report a problem

[Open an issue](https://github.com/erencevikk/PilotPing/issues/new) and include:

- PilotPing version and package type (Setup or ZIP)
- your simulator
- what you expected and what happened

Do not post tokens, account codes or unedited logs.

---

## Türkçe

**Teker koyduğun noktayı ve puanını neyin etkilediğini gör.** PilotPing uçuşunu bilgisayarına kaydeder, yaklaşmanı 3B izletir.

**[⬇ Windows için indir (v2.0.7)](https://github.com/erencevikk/PilotPing/releases/download/v2.0.7/PilotPing-v2.0.7-Setup.exe)** · **[Taşınabilir ZIP](https://github.com/erencevikk/PilotPing/releases/download/v2.0.7/PilotPing-v2.0.7-Portable.zip)** · [Site](https://pilotping.app/) · [İndirme sayfası](https://pilotping.app/download.html)

Windows 10/11 x64 · MSFS 2020/2024 · X-Plane 11/12 deneysel · Yerel kayıt için hesap gerekmez

**[Türkçe kılavuzun tamamı: README_TR.md](README_TR.md)**

---

<div align="center">

Made by **Eren Çevik** · Free, no ads, no subscription

</div>
