<p align="center">
  <img src="assets/pace-logo.png" alt="PACE" width="420">
</p>

<p align="center"><b>Personal Accounting, Cashflow &amp; Expenses</b></p>

PACE is a Windows desktop app for tracking spending, savings, bills, payslips, overtime and tax relief. This repository holds its releases and the file the app reads to find updates.

Your records stay on your own PC. Nothing from them is kept here.

## Download

**[Download PACE v0.6.1](releases/v0.6.1/PACE_v0.6.1_Setup.exe)** · [Release note](releases/v0.6.1/PACE_v0.6.1_ReleaseNote.pdf)

If you use Money tracker, the first name of PACE, close it first. Your records move over by themselves.

Run the setup file and click Install. If Windows shows "Windows protected your PC", click More info, then Run anyway. It appears because the file is not signed.

Once PACE is installed, it can update itself from here.

## New in v0.6.1

- **Made by Noctis Origin.** Its name and logo are in the app, the setup file and the release note.
- **Clearer sync.** Adding a phone is clearer, and the Sync page shows the web address in use.
- **New web address.** PACE on the PC can follow your sync service to a new web address by itself.

PACE on iPhone, with sync, came in v0.6.0. Set it up in PACE under Settings, Sync. The full list is in the [change log](CHANGELOG.md).

## What is where

| Place | What it holds |
|---|---|
| [`releases/`](releases/) | One folder per version, with its setup file, release note and `version.json` |
| [`update/pace.json`](update/) | The latest version, read by the app |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in every version |
| `assets/` | The logo used on this page |
