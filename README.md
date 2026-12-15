# catch-every-double-booking

[![make.fun · u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684](https://make.fun/badge/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684.svg)](https://make.fun/bounty/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684)
[![rank](https://make.fun/badge/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684/GGOY123/catch-every-double-booking/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684)
[![reward](https://make.fun/badge/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684/GGOY123/catch-every-double-booking/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684)

## Entry Text

Catch every double-booking (Excel 365)
A = room, B = start, C = end, rows 2:200. Paste in E2:
=FILTER(A2:C200,COUNTIFS(A2:A200,A2:A200,B2:B200,"<"&C2:C200,C2:C200,">"&B2:B200)>1,"No overlaps")
Example: Room A 9:00-10:00 and Room A 9:30-10:30 both spill; Room A 10:30-11:00 does not (back-to-back is fine); Room B 9:15-9:45 does not (different room).
Use when: checking 200 bookings or shifts against each other — roughly 20,000 pairs by eye becomes one spill listing only the clashes.
Checklist: B and C must be real Excel times, not text like "9am", or comparisons break; a booking past midnight needs date+time in both columns; trim the 2:200 range to your last booking; equal start/end (zero length) never counts as a clash.

## Output

`node main.ts` writes that single text, 727 characters, to `/output/entry.txt` (the directory is created recursively). Before writing it checks the 1-1000 character gate, that one line starts with `=`, and that `Example:`, `Use when:` and `Checklist:` are all present; any failure exits 1 with the reason.

## Why this formula

For each booking, `COUNTIFS` counts the same-room rows that
start before it ends and end after it starts. The row
always counts itself, so a count above 1 is the overlap
signal. Both comparisons are strict: Room A 9:30-10:30 and
Room A 10:30-11:00 share only an endpoint and do not
clash, and the room criterion keeps Room B out of Room
A's count entirely. `FILTER` then spills just the clashing
rows, or "No overlaps" when the calendar is clean. Pivot
reports, unpaid-invoice lists and messy-list cleaning
already filled the field census, so this guide takes the
unclaimed chore and trades roughly 20,000 pair checks by
eye for one short list.

## Run it

```bash
node main.ts
```

This will create `/output/entry.txt` containing the embedded entry text.
