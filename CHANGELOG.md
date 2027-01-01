# Changelog

All PACE releases, newest first. Version numbers are major.minor.patch, by the size of the change. Times are UTC+8. Versions before 0.3.0 were called Money tracker.

## [0.7.0] - 2027-01-02 (Saturday)
- Summary: a new page with the money in, spent, saved and left over of a month, each compared with the month before. The running month is compared with the same days of the last one.
- Spending by tag: every group and tag with its amount and share, and how much more or less than before. Select one to see its transactions.
- Six months side by side, money in by tag, savings by goal, the average for each day, days without spending and the five biggest purchases.
- Save and owe: bills and loans with a long name are easier to read.
- Dates that you type on the PC are also shown in words, such as Thursday, 31 December 2026, so the day and month cannot be mixed up.
- New icons for the Family, Personal, and Insurance and tax groups. The side menu fits in a smaller window.
- A month without records says so plainly. The Sync page says "Changes to send" while something is waiting.
- iPhone app 0.7.0: the same Summary, under More and from Transactions. Tap a tag to see its records, or a month in the chart to open it. Tab names fit on one line, and the OT hours on a payslip have a label.

## [0.6.1] - 2027-01-01 (Friday)
- PACE is now made by Noctis Origin. The name is at the top of the window, and the logo is on the About page, in the setup window and in this release note.
- Add a phone: the button now says that the 12-character code comes next. A code that is running out is replaced.
- The iPhone app tells you when you typed the recovery code instead of the 12-character code. This part comes with the next update of the iPhone app.
- The Sync page shows the web address in use.
- PACE on this PC can follow your sync service to a new web address by itself. An iPhone stays on the old address until you add PACE to its Home Screen again.

## [0.6.0] - 2027-01-01 (Friday)
- PACE on iPhone: a web app that you add to the Home Screen, at no cost and without the App Store. It has Home, Transactions with the calendar, Save and owe, Payslips, Tax relief, OT record, Tags and the five themes.
- The iPhone app opens and saves without internet. It fits every iPhone size, upright and sideways, and follows the text size you set on the iPhone.
- Sync, in Settings: keeps the same records on this PC and the iPhone, through your own Cloudflare account on its free plan.
- Every record, receipt and payslip is locked on your device before it is sent. Only your passphrase or your recovery code opens it, so nobody can reset it for you.
- When you change the same record on both devices, PACE uses the newer one, keeps the other and lets you choose.
- Your devices: add a phone with a code, or remove one. A removed phone clears its records when it next opens with internet.
- Moving to a new PC: enter your recovery code on the first screen and your records come back.
- App lock on the iPhone: a 6-digit PIN.
- The setup file now asks Windows to read the PACE icon again, so the taskbar should show the new one.

## [0.5.0] - 2027-01-01 (Friday)
- OT record: type in the date, start, end and task of each OT. PACE works out the hours, also past midnight, and warns when two entries overlap.
- PACE marks SAT/SUN and names each public holiday, national and Selangor only. Leave, such as Annual Leave, is a dropdown.
- Export .xlsx: writes the timesheet in the fixed template, with its date and time formats, totals, name and submission date. You set how the file name starts; your name and the month of the export follow.
- New icon and logo for PACE, in the style of WAVE.
- Themes page with five looks: Dark Glass, Light Glass, Misty Sage, Ember and Armour White.
- Shorter side menu. Settings, Themes, About and Check for update are at the bottom. Tags and Add transaction are now on the Transactions page.
- Check for update and About have a cleaner layout, with links to the release note and the changelog.

## [0.4.0] - 2026-12-31 (Thursday)
- Check for update: a button in the side menu, on its own page and in Settings. The version at the top of the window opens it too.
- When a new version is ready, Home shows it with Update App. The download shows its progress. PACE also looks again every 4 hours while it is open.
- Credit card designs: choose from 154 cards of 12 banks, such as CIMB PETRONAS Visa Platinum-i and BSN Visa Platinum Al-Aiman. PACE draws them in similar colours. They are not the artwork of the banks.
- Your name is on every card, from the first setup or from Settings. The card number is always a dummy.
- Use my own picture: put a picture of your own card on it. The picture stays on your PC and in the backups you save.
- Save and owe: add and edit credit cards there.

## [0.3.1] - 2026-12-31 (Thursday)
- Fixed: PACE could close by itself, without a message, when a file window opened or closed, such as when you upload a payslip. The same fix covers receipts, backups and exports.
- PACE now keeps its error log between starts, on your PC only, so a sudden close can be looked into.

## [0.3.0] - 2026-12-31 (Thursday)
- The app is now called PACE: Personal Accounting, Cashflow & Expenses. It has its own logo.
- One setup file. It installs PACE for the signed-in Windows user, without administrator rights, with a Start menu entry and a desktop shortcut.
- Updates: PACE looks for a new version on the Dane Store GitHub at every start. Update App downloads it, checks its SHA-256, installs it and opens PACE again.
- Records from Money tracker move over by themselves. An update or uninstall does not remove them.

## [0.2.0] - 2026-12-31 (Thursday)
- Payslips: upload one or more PDFs. The app fills in basic pay, overtime with hours and rate, allowances, reimbursements, EPF, SOCSO, SKBBK, EIS and PCB.
- You check every figure before it is saved. The lines must add up to the net pay.
- Net pay is recorded as income. A salary that you already typed in is linked and not added twice.
- Month by month table, PCB of the year and changes in basic pay.
- EPF, SOCSO and EIS from your payslips fill in the tax relief.

## [0.1.1] - 2026-12-31 (Thursday)
- Add transaction: Group and Tag are dropdowns. The Tag list shows only the tags of the chosen group.

## [0.1.0] - 2026-12-31 (Thursday)
- First test build, under the name Money tracker. It runs without installing and works offline, with all records on your PC.
- Income, expenses and transfers, each with a group and a tag. Untagged records wait as drafts.
- Account cards with the balance and the spending of the month. Credit card repayments and savings do not count as spending.
- Calendar with the spending of each day and the national and Selangor holidays of 2026 and 2027.
- Savings goals, bills, loans, BNPL, credit cards and money between friends.
- Tax relief with the 2026 limits, linked expenses and receipts.
- Light and dark theme, backup and restore, and export to CSV.
