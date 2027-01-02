<p align="center">
  <img src="docs/icon.png" width="92" alt="SalahRemind crescent icon">
</p>

<h1 align="center">SalahRemind</h1>

<p align="center">
  A quiet Windows tray companion for prayer times, a holiday calendar, and simple reminders.
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-ready%20to%20run-7EAE9C?style=flat-square&labelColor=1A1E1C">
  <img alt="Umm Al-Qura" src="https://img.shields.io/badge/Times-Umm%20Al--Qura-7EAE9C?style=flat-square&labelColor=1A1E1C">
  <img alt="Asr" src="https://img.shields.io/badge/Asr-Hanafi%20%7C%20Shafi%27i-7EAE9C?style=flat-square&labelColor=1A1E1C">
</p>

<p align="center">
  <a href="#install">Install</a>
  ·
  <a href="#use">Use</a>
  ·
  <a href="https://github.com/zon4l/salahremind">Source code</a>
</p>

This repository is the publish-ready Windows build. Keep `SalahRemind.exe` and the `_internal` folder together.

## Screens

<p align="center">
  <img src="docs/prayer.png" width="280" alt="Prayer screen with Hanafi Asr times">
  <img src="docs/lock.png" width="280" alt="Prayer lock asking whether the current prayer has been prayed">
  <img src="docs/calendar.png" width="280" alt="Calendar with public holidays for the saved location">
</p>

<p align="center">
  <img src="docs/flyout.png" width="240" alt="Compact tray flyout">
  <img src="docs/reminders.png" width="240" alt="Reminder list">
  <img src="docs/reminder-form.png" width="240" alt="New reminder form">
</p>

## Install

1. Download or clone this repository.
2. Keep `SalahRemind.exe` next to `_internal`.
3. Run `SalahRemind.exe`.

The app stays in the system tray and starts with Windows. Settings are saved in `%APPDATA%\SalahRemind\state.json`.

## Use

| Action | Result |
| --- | --- |
| Single-click the tray icon | Compact flyout near the tray |
| Double-click the tray icon | Full window |
| Close either window | Hide back to the tray |
| Right-click → **Open SalahRemind** | Full window |
| Right-click → **Quit** | Exit the app |

On first launch, enter a city, postcode, or address. Prayer and Calendar share that location until you change it.

Times use the **Umm Al-Qura** method. On Prayer, choose **Hanafi** or **Shafi'i** for Asr. The default is Hanafi.

<p align="center">
  <img src="docs/prayer.png" width="280" alt="Hanafi Asr at 5:29 PM">
  <img src="docs/prayer-shafi.png" width="280" alt="Shafi'i Asr at 4:33 PM">
</p>

## Prayer reminders

Until a prayer is marked as prayed, SalahRemind notifies you 15 minutes before, when the prayer begins, and every 15 minutes after that with the elapsed time.

Opening the app during a prayer shows the lock screen. **I have prayed** clears that prayer. **Not yet** dismisses the lock until you open the window again. The lock also clears when the next prayer starts.

## Calendar and reminders

The calendar highlights public holidays for the saved country.

Reminders can repeat on all days, weekdays, or weekends; all day or 9–5; and every 15 minutes, 30 minutes, 1 hour, 2 hours, or 3 hours.

## Source

Python source, tests, and development notes are in [zon4l/salahremind](https://github.com/zon4l/salahremind).
