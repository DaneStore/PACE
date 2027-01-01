<p align="center">
  <img src="assets/pace-logo.png" alt="PACE" width="420">
</p>

<p align="center"><b>Personal Accounting, Cashflow &amp; Expenses</b></p>

PACE is a Windows desktop app for tracking spending, savings, bills, payslips, overtime and tax relief. This repository holds its releases and the file the app reads to find updates.

Your records stay on your own PC. Nothing from them is kept here.

## Download

**[Download PACE v0.7.0](releases/v0.7.0/PACE_v0.7.0_Setup.exe)** · [Release note](releases/v0.7.0/PACE_v0.7.0_ReleaseNote.pdf)

If you use Money tracker, the first name of PACE, close it first. Your records move over by themselves.

Run the setup file and click Install. If Windows shows "Windows protected your PC", click More info, then Run anyway. It appears because the file is not signed.

Once PACE is installed, it can update itself from here.

## New in v0.7.0

- **Summary:** each month's money in, spent, saved and left over, compared with the month before.
- **More detail:** spending by tag, six months side by side, savings by goal and the biggest purchases.
- **On iPhone too:** the same Summary is in the iPhone app.

To use PACE on iPhone, open Settings, Sync in PACE on the PC. The full list is in the [change log](CHANGELOG.md).

## What is where

| Place | What it holds |
|---|---|
| [`releases/`](releases/) | One folder per version, with its setup file, release note and `version.json` |
| [`update/pace.json`](update/) | The latest version, read by the app |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in every version |
| `assets/` | The logo used on this page |
