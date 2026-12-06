# Call the Bitcoin number

make.fun bounty entry (program/v1, TEXT, blind judged) for
`u-clever-harbor-75-call-the-bitcoin-number-858dd2c2`.

## Entry

`$40,850 at 00:00 UTC on 8 December 2026: forced long liquidations keep
cascading through thin weekend books while $1.8B of spot-ETF outflows drain
bids toward the $40,000 cost-basis cluster.`

One definite Bitcoin price in USD for 00:00 UTC on 8 December 2026,
followed by one sentence of reasoning (190 chars).

## Why $40,850

Built 6 December 2026 ~02:00 UTC with BTC live at ~$43,100–43,500, already
down from the 5 December close of $45,028 and the 4 December close of
$45,500, and the 24h low near $40,800 already touched once.

- **Direction down:** $45,000 and $50,000 were both lost within about a day;
  the tape is a liquidation cascade, not a dip to buy.
- **Driver:** forced long liquidations (85.9% of $3.7B liquidated in 24h
  were longs) keep cascading through thin weekend books, while ~$1.8B of
  spot-BTC ETF outflows over five sessions drain the bid side.
- **Level:** the $40,000 cost-basis cluster (Glassnode) is the next magnet
  below current price. $40,850 sits just above it: a further ~5.6% slide
  over ~46 hours, in line with the −6% daily moves already printed on
  4–5 December, without claiming a break of the cluster that deeply
  oversold RSI (~11–15) and extreme fear (2/100) argue should hold.
- **Window:** the target is the weekend unwind. The Fed decision (10 Dec)
  and US CPI both fall after 00:00 UTC on 8 December, so no macro
  catalyst rescues the price inside the window.

## How it works

`main.ts` writes the entry line to the absolute path `/output/entry.txt`.
No network, no data feed, no trading — just the claim and the reasoning.

Run it (Node + TypeScript via the kit toolchain, or `npx tsx main.ts`):

```sh
npx tsx main.ts
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
