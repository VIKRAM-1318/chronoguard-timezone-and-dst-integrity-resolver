# ChronoGuard — Timezone and DST Integrity Resolver

> Finds timezone and daylight-saving-time (DST) errors in schedules, timestamps, and recurring events — and resolves them to one consistent answer.

## The problem

Timezones are a quiet source of wrong data: a meeting stored without its timezone, a recurring event that shifts by an hour when DST changes, a report that mixes UTC and local time, a deadline that means a different day depending on where it is read. The errors are small, the consequences are not — missed meetings, wrong cut-offs, and reports that cannot be reconciled.

## Who it is for

- Engineers and analysts working with schedules, logs, or recurring events across timezones
- Operations and support teams coordinating across regions
- Anyone who has ever had a meeting move by an hour after a DST change

## What you get

This repository is the public companion to the Agensi skill **ChronoGuard — Timezone and DST Integrity Resolver** (Free). The skill itself runs as a guided workflow on Agensi; this repo contains the documentation and a worked example so you can see exactly what the output looks like before you use it.

| Deliverable | Format |
|---|---|
| Timezone integrity check | List of ambiguous or inconsistent timestamps with the fix for each |
| DST transition review | Recurring events checked across DST boundaries |
| Worked example output | Markdown example in `examples/` |

The skill resolves the cases you provide; it does not connect to your calendar or database. Always confirm the resolved time against the source system before acting on it.

## Worked sample output

> **Example only** — the extract below is an illustrative example, not a real schedule, a real customer, or a result achieved for any organisation.

```text
Events checked: 12
Issues found: 3

1. Weekly standup, Mondays 09:00 Europe/London
   - Problem: stored as a fixed UTC offset; after the DST change it
     will occur at 10:00 local time instead of 09:00.
   - Fix: store as 09:00 Europe/London (IANA zone), not as UTC+01:00.
2. Release cut-off "2026-11-29 17:00"
   - Problem: no timezone attached — reads as 17:00 in every region.
   - Fix: record as 2026-11-29T17:00:00+05:30 (Asia/Kolkata).
3. Report window "last 24 hours"
   - Problem: log timestamps in UTC, report labels in local time.
   - Fix: convert at display time; keep storage in UTC throughout.
```

The full worked example is in [`examples/sample-output.md`](examples/sample-output.md).

## How to use it

1. Open the skill on Agensi: <https://agensi.io/skills/chronoguard-timezone-and-dst-integrity-resolver> — **Free**
2. Provide the timestamps, schedules, or recurring events to check, with their timezones where known.
3. Work through the integrity check and apply the fixes it suggests.
4. Re-check recurring events before each DST transition.

## Project structure

```text
chronoguard-timezone-and-dst-integrity-resolver/
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md
```

## Links

- GitHub: <https://github.com/VIKRAM-1318>
- LinkedIn: <https://www.linkedin.com/in/vikram1318>
- Agensi creator page: <https://www.agensi.io/creators/agensi-io-creators-vikram-r>

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Vikram R.
