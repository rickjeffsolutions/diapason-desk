# CHANGELOG

All notable changes to DiapasonDesk will be noted here. I try to keep this up to date but honestly sometimes I batch a few things together.

---

## [2.4.1] - 2026-05-08

- Fixed a regression in the wind chest pressure graph that caused readings above 4" WC to render off-canvas on smaller screens (#1337). No idea how this survived QA for two releases.
- Humidity spike threshold alerts now correctly debounce within a 6-hour window instead of firing repeatedly — several users reported their on-call person getting 40+ SMS messages after a rainstorm (#1421)
- Minor fixes

---

## [2.4.0] - 2026-03-22

- Added bulk voicing appointment scheduling — you can now queue up multiple ranks in a single session block instead of entering them one by one (#892). This was the most-requested thing in the feedback form by a wide margin.
- Organ builder calendar sync now supports iCal feeds in addition to the Google Calendar integration, which should unblock everyone who kept emailing me about Outlook (#901)
- Tuning log entries now let you flag individual stops as "deferred — monitor" so they show up in the predictive maintenance queue without being marked as active issues
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched a divide-by-zero crash in the principal chorus deviation model when an instrument has fewer than 3 logged tuning events. Embarrassing bug, sorry about that (#441)
- The toe board repair history timeline now correctly orders entries by service date rather than entry creation date, which was causing some confusing displays for instruments with retroactively added records

---

## [2.2.0] - 2025-08-14

- Instrument fleet view is completely reworked — you can now filter by temperament, console type, and last service date all at once. The old filter UI was honestly a mess and I should have fixed it sooner (#388)
- Added CSV export for full tuning history per instrument, including wind pressure readings and voicing notes. Conservatories kept asking for this for their maintenance records.
- Email digest now includes a "coming due" section that surfaces instruments predicted to need attention within 90 days based on historical tuning drift patterns (#412)
- Performance improvements