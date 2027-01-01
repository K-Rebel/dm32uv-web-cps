# DM-32UV & UV-5R Web CPS Studio
![DM-32UV Web CPS Studio](screenshot.jpg)

A free browser-based programmer (CPS) for the Baofeng DM-32UV (DP570UV) running factory firmware, and the Baofeng UV-5R. Nothing to install — open the page in Chrome or Edge, plug in your programming cable, and read, edit, and write your radio over Web Serial.

**Try it live:** https://dm32-program.pages.dev/ (mirror/fallback: https://dm32-program.netlify.app/)

⭐ If this tool helps you, please star the repo — it helps other DM-32UV owners find it.

**Proof video (60s, real read & verified write):** https://youtu.be/vcYYrYxnLkc
**Demo/tour video:** https://youtu.be/KKPmOAeWUWI

## Features

- Repeaters near my ZIP: type your ZIP code and get the nearest FM repeaters (2m/70cm) from a built-in HearHam
- dataset, tick the ones you want, and they land in a new zone ready to write — no CSV export or paste needed (FM only; DMR via RepeaterBook paste/CSV)
- **What users are saying** - moderated feedback section.
- Full codeplug read/write for the DM-32UV on factory firmware: channels, zones, contacts, RX groups, scan lists, and radio settings
- UV-5R support in the same tool via the header profile switcher: 128 channels, clone-mode read/write with byte-for-byte read-back verification and a pre-write backup
- Prebuilt 350+ channel library, RepeaterBook paste/CSV import, and CHIRP CSV import/export
- Simulator mode — explore the tool and build a codeplug with no radio connected
- Downloadable offline copy: a single HTML file that runs with no internet (Web Serial still works locally)
- No account and no sign-up. Your codeplug never leaves your computer — all radio work happens locally in your browser

## Requirements

- Desktop Chrome, Edge, or another Chromium-based browser (Web Serial API)
- A USB programming cable for your radio

## Safety

Always read your radio and save a backup before writing anything. Writes are verified by reading back.

## Version

Current release: v4.4.4 (2026-12-31). Fixes untested-firmware (.050) Write/Restore Chrome gesture failure, regenerates contacts index (name + DMR ID sorted), RadioID import accepts user.csv / cbridge_user.csv / users.json, phone save-link banner, K7NAZ Williams repeater added. Hardware-tested read/write/contacts on .048; .050 fix targeted but not yet proven on .050 hardware.

## License

MIT — see the LICENSE file in this repository.
