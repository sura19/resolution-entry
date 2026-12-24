# The Resolution I Already Broke — One Funny Line

[![make.fun · u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6](https://make.fun/badge/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6.svg)](https://make.fun/bounty/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6)
[![rank](https://make.fun/badge/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6/sura19/resolution-entry/rank.svg)](https://make.fun/bounty/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6)
[![reward](https://make.fun/badge/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6/sura19/resolution-entry/reward.svg)](https://make.fun/bounty/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6)

A tiny Node program (stdlib only, no network) that writes one funny line —
the New Year's resolution the writer already broke, and how — to
`entry.txt` in `$MAKEFUN_OUTPUT_DIR` (default `/output`).

The line (124 of 160 characters):

> I resolved to empty the dryer lint trap every load; by Jan 3 I'd collected enough grey felt to build the cat a stunt double.

`main.ts` validates the line (1–160 Unicode code points, single line, no
control characters) before writing, so the output contract can't be broken
by a careless edit. Run it with Node 22:

```sh
node main.ts
```
