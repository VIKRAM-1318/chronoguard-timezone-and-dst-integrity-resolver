# Sample output — ChronoGuard (example)

> **Example only.** This is an illustrative worked example, not a real schedule, a real customer, or a result achieved for any organisation. All events and times are fictional.

## Input (fictional)

- 12 events checked: weekly standups, release cut-offs, report windows, across Europe/London, Asia/Kolkata and UTC

## Issues found

| # | Event | Problem | Fix |
|---|---|---|---|
| 1 | Weekly standup, Mondays 09:00 Europe/London | Stored as a fixed UTC offset; after the DST change it will occur at 10:00 local time | Store as 09:00 Europe/London (IANA zone), not UTC+01:00 |
| 2 | Release cut-off "2026-11-29 17:00" | No timezone attached — reads as 17:00 in every region | Record as 2026-11-29T17:00:00+05:30 (Asia/Kolkata) |
| 3 | Report window "last 24 hours" | Log timestamps in UTC, report labels in local time | Convert at display time; keep storage in UTC throughout |

## Verdict

**3 issues in 12 events.** The remaining 9 events were consistent (timezone attached, IANA zone used for recurring events).

## Recommended next steps

1. Re-store the standup with its IANA timezone before the next DST transition.
2. Add a timezone to every cut-off and deadline.
3. Re-check all recurring events before each DST transition.
