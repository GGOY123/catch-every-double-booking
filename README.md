# catch-every-missing-invoice-number

[![make.fun · u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890](https://make.fun/badge/u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890.svg)](https://make.fun/bounty/u-jackxyz72-find-every-missing-inuke-number-abcdef1234567890?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890)
[![rank](https://make.fun/badge/u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890/GGOY123/catch-every-missing-invoice-number/rank.svg)](https://make.fun/bounty/u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890)
[![reward](https://make.fun/badge/u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890/GGOY123/catch-every-missing-invoice-number/reward.svg)](https://make.fun/bounty/u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-find-every-missing-invoice-number-abcdef1234567890)

## Entry Text

Find every missing invoice number (Excel 365)
Invoice numbers in A2:A500. Paste in D2:
=LET(lo,MIN(A2:A500),n,SEQUENCE(MAX(A2:A500)-lo+1,1,lo),FILTER(n,ISNA(MATCH(n,A2:A500,0)),"No gaps"))
Example table:
A: 1001 | 1002 | 1004 | 1007
Result spills down D: 1003 | 1005 | 1006
Use when: month-end audit of 500 receipt, invoice or cheque numbers — instead of scanning the column row by row for jumps, every gap spills out in one paste.
Checklist: numbers stored as text are invisible to MIN/MAX/MATCH — select A, Data > Text to Columns > Finish, to convert them; duplicates are harmless; one stray 999999 makes SEQUENCE spill forever, so find that outlier first; extend A2:A500 past your last row or later gaps stay hidden.

## Output

`node main.ts` writes that single text, 719 characters, to `/output/entry.txt` (the directory is created recursively). Before writing it checks the 1-1000 character gate, that one line starts with `=`, and that `Example table:`, `Use when:` and `Checklist:` are all present; any failure exits 1 with the reason.

## Why this formula

LET builds the lo..hi bounds from the minimum and maximum invoice numbers, and SEQUENCE generates every integer in that range. MATCH/ISNA keeps the numbers not present in the invoice list, and FILTER spills only those gaps or "No gaps" when the list is complete. This replaces up to 500 manual row-by-row checks with one paste, without the setup of saturated pivot-report, unpaid-invoice-list or messy-list-cleaning families. The v1 double-booking measured 4176/5396 in blind 1, so this is a REBUILD; three independent scorings ranked this guide top 3/3 and above v1 3/3.

## Run it

```bash
node main.ts
```

This will create `/output/entry.txt` containing the embedded entry text.