# Trencher live report

Updated 2026-11-29T13:17:26Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 406 routine calls and 0 plan-limit hits in 48h
- Watch log: 67 coins being followed, 4738 filed, 0 would-buys (6h follow, sampled every 2 min)

## Scorecard (after fees)
- 22 closed, 3 won (14%), net $-25.79
- Per trade (expectancy) $-1.17; avg win $+1.43, avg loss $-1.58
- Gross $-6.96; costs $18.83 (fees $14.66 + slippage $4.17), on top of a gross loss
- Give-back: peaked 1.36x on average, banked 0.86x
- Hit 1.5x+ and still closed red: 2
  - CPU peaked 1.63x, $-0.43  
    CA `5JbRYEz844bwnKbGx4dRHhrJ6zjrJ194CKdDXtzwgaXo`
  - FLOAT peaked 1.64x, $-0.76  
    CA `Bv1a7cEj5aRnJQhMw4kRQqAFesMSd5LwcDnUzq52BMmr`
- By exit:
  - time stop: 10, 1 won, net $-8.24, fees+slip $8.34, peak 1.22x → 0.87x
  - stop loss: 9, 0 won, net $-21.73, fees+slip $7.78, peak 1.08x → 0.65x
  - trailing stop: 2, 2 won, net $+4.21, fees+slip $2.04, peak 3.32x → 1.72x
  - other: 1, 0 won, net $-0.03, fees+slip $0.67, peak 1.4x → 0.99x

## Open positions
- none

## Recent trades
- 06:19Z CLOSE AAPLCAT -31% ($-3.14), fees $0.73  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- 07:37Z BUY ANAKIN $10.01, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z SELL ANAKIN for $8.58, fees $0.34  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z CLOSE ANAKIN -14% ($-1.43), fees $0.70  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:10Z BUY ANAKIN $10.00, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:55Z SELL ANAKIN for $7.98, fees $0.33  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:56Z CLOSE ANAKIN -20% ($-2.02), fees $0.69  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 20:22Z BUY Slingoor $10.00, fees $0.39  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:24Z SELL Slingoor for $7.14, fees $0.34  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:25Z CLOSE Slingoor -29% ($-2.86), fees $0.74  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last closes
- HYPERCHAN: -5% ($-0.49), time stop: 45 min and only 1.05x  
  CA `3ApVr1xphYMpi9dn3rpqU4hwvpmCQDVwxET1rdCDpump`
- PILLSEY: -31% ($-3.59), stop loss -20% hit (0.78x)  
  CA `J5jxG3PFaWpj6BLEQExyC6FSqSvaTKNdQ9G3sZwBpump`
- Leverhedge: -3% ($-0.32), time stop: 76 min and only 1.06x  
  CA `FWatMYieKhRuJ1yuTcmVG1njRhZWwqHwjR11pBympump`
- PAWCAT: +1% ($+0.07), time stop: 45 min and only 1.10x  
  CA `762ZqBCd5m2q3QJ5UPkFL5rqdEUeygNkfTZrpGEZpump`
- BLUE: -30% ($-2.98), stop loss -20% hit (0.78x)  
  CA `CPoGSmcjprCvzA2MFYLJMpQkGjmgVzKg4RVwMdrzpump`
- SIS: -31% ($-3.31), stop loss -20% hit (0.76x)  
  CA `FdKdpz11GsTofLaNiddrhxrsE4APZYSSfLFqQ9YKpump`
- AAPLCAT: -31% ($-3.14), stop loss -20% hit (0.76x)  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- ANAKIN: -14% ($-1.43), time stop: 45 min and only 0.94x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- ANAKIN: -20% ($-2.02), time stop: 45 min and only 0.88x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- Slingoor: -29% ($-2.86), stop loss -20% hit (0.79x)  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last scan
- 13:17Z: 4 coins, 3 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 13:07Z 凌龙 (DIP, $104,202 mcap, $937 5m vol): REJECT, 5m volume $937 is dead (<$2,000) (V1)  
  CA `FcNhZdWvpxN4cmaxdQSu1yVf18himz28TcUw8orZ1avF`
- 13:03Z Taurus (MIGRATED, $81,824 mcap, $7,200 5m vol): PASS at conviction 3, PASS — chasing, 7.5% off a $88k high on a migrated coin with 5m flow under pace and no printed higher low. Blocker: "chasing" plus "flow below pace". (V1, V6)  
  CA `CkH6e3fUVPyhkPeG1FQb3VSDrvD9g9U54Vo8xzHMpump`
- 12:58Z WOLF21 (MIGRATED, $76,236 mcap, $10,318 5m vol): PASS at conviction 3, PASS. WOLF21 is the volume leader in a 26-copy "alpha" field, but 5m flow is at 0.42x pace, the 5m buy share is 0.48, and the 15m candles are a saw-tooth. Blocker: "flow below pace" (V1, V6, V13).  
  CA `3SwVWzvaXa7Pure7PdjRAncQrNrej4srVvySpwXHpump`
- 12:52Z MemeGuys (DIP, $921,831 mcap, $5,429 5m vol): PASS at conviction 3, PASS: flow below pace, no catalyst, and the site doesn't show this CA. Blocker "flow below pace" (theme 0.67x pace, 5m $5.4k). Passing (V6, V13).  
  CA `5psLpCxHLBLRQtBA2tCgDjYrqmEtoxvxuPzn85g5pump`
- 12:50Z STEADY (MIGRATED, $500,792 mcap, $5,281 5m vol): PASS at conviction 3, PASS: 5m flow is at 0.62x its hourly pace on a MIGRATED coin, with no printed breakout and a theme running at 0.48x. Nobody is arriving for this one (V1, V6).  
  CA `AvvXpCVph4PtJ5urfhetPkdZYh8o4uW7CawUA2MK8hFT`
- 12:48Z Joe (MIGRATED, $33,024 mcap, $51,457 5m vol): PASS at conviction 3, PASS — four minutes old, 22% off a peak it hasn't stabilized under, no printed higher low, and the "joe" theme has no news behind it. Blocker: too new / no higher low (V1, V6).  
  CA `EB8AoYDjq8FeAYGWWxeoeBCH4R4vq3ZHE2TY2BEQpump`
- 12:41Z MoonDoge (MIGRATED, $477,703 mcap, $5,791 5m vol): PASS at conviction 3, PASS: MoonDoge is in the shallow band with no breakout, sell-heavy 5m flow (54 buys vs 92 sells), and a 16-copy ticker field. Its site shows "CA TBA" on a half-day-old domain. Blocker: "no breakout" (V1, V13).  
  CA `DfJiZgqHebN7zD9wtJ7kqmVdNeLJUCKEoh9pnrqDpump`
- 12:37Z NEMU (MIGRATED, $63,323 mcap, $63,681 5m vol): PASS at conviction 2, PASS: NEMU is 10% off a 14-minute-old peak after a +29% 5m candle, with no printed higher low and 9 copies of the ticker. Chasing, too new, crowded. (V1, V6, V13)  
  CA `FNbW2igj9iRAFoSHUNKk8kXgUP7FbiVBEPfn2qQApump`
- 12:35Z CBUCKS (MIGRATED, $6,598,133 mcap, $2,213 5m vol): REJECT, Top 10 hold 25.3% ex-pool (>25%) (V13)  
  CA `DtcicPCKTKeAh7TDEzTym3hXeoHAoMiBdYJhMYxZpump`
- 12:34Z POD (MIGRATED, $69,097 mcap, $2,143 5m vol): PASS at conviction 3, PASS: chasing spike. POD is up 50% on its last 5m candle with sellers outnumbering buyers (10 vs 17), and it has no named catalyst. Wait for a retrace and a higher low. (V1, V6)  
  CA `EPLKeTrfCPLs32Jf6GnwJcntDAx5smoZyTviqKjkupod`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- flow below pace: blocked 43, ran 4, dumped 31, flat 3, open 5 (saving losses: keep it)
  - ran: DIHBALL up to 1.78x  
    CA `99CQuNiF6WN44xyKqPP9N41x5R9Uu8MkTM9CK3Rzpump`
  - ran: SPSC up to 1.58x  
    CA `EjdrRG2si1FQ3Bme5g6WSYNHJDrsKUrbGB4Z5xaopump`
  - ran: John up to 1.61x  
    CA `EvN4RDyoqUTpCcrvz5QTAdHVqypgxV4MCR77Bfnjpump`
- too new / sniping: blocked 41, ran 4, dumped 37, flat 0, open 0 (saving losses: keep it)
  - ran: FARM up to 1.65x  
    CA `2dynAjPBnkqzjUwozgn8pDRkCf7k7CDJkLfcf4rupump`
  - ran: twizzy up to 1.53x  
    CA `5MMjWXUunevwcrrgRpoT1m9S6MFx4jVo335GaqWYpump`
  - ran: KarenBench up to 1.99x  
    CA `38F5qx3tSkwSxA4TSxbWZ4UkW1tAxiCvbXLYjdgHpump`
- near the high / chasing: blocked 40, ran 10, dumped 26, flat 3, open 1 (saving losses: keep it)
  - ran: Meme up to 2.06x  
    CA `CV1NPi8L2PSYMfALBh7GCfUwELZzG3DrLUUjCkeapump`
  - ran: IceBall up to 1.67x  
    CA `6PFm828RKNJqKvjXQz82hhGvGNWFXZcBHNCF4U7spump`
  - ran: CELL up to 1.82x  
    CA `B7gcRhyzBcyUsLoUinjh6rsmjtfYWHD5b7bz4EHxpump`
- top 10 over 25%: blocked 30, ran 9, dumped 19, flat 1, open 1 (saving losses: keep it)
  - ran: SPEC up to 1.86x  
    CA `6DmC5KR6DF62Gfz5oe8uVkNFrQb5N3kdXpKswA7pump`
  - ran: MEMES up to 1.72x  
    CA `HpN63T13XBcp2xmM6yRkGPB5HMwxtXTghCQjooS8pump`
  - ran: Groo up to 1.59x  
    CA `9QWaXqTJ8VxKwbxP3T36vdpXDv1SPEEEUCzxhm8Mpump`
- other: blocked 16, ran 4, dumped 11, flat 1, open 0 (saving losses: keep it)
  - ran: Bagwork up to 1.81x  
    CA `5qDeCs9MkTAhk6q76XvKrZgimoQdJowuSWbjSZKvpump`
  - ran: alidade up to 1.69x  
    CA `GMazirEF2qizHL3CfwvoLtVuodG66pX44AZRLDetpump`
  - ran: QUANT up to 2.45x  
    CA `7iTmo8wJZdUKqCixBhThWszTju98NNyyqaYBv5jbpump`
- falling knife (code): blocked 16, ran 4, dumped 12, flat 0, open 0 (saving losses: keep it)
  - ran: Split up to 1.54x  
    CA `HAP9FcXubD88SjRHMY1kr5iukpRZgeMAgCBam3Vtpump`
  - ran: KarenBench up to 1.55x  
    CA `6wypr7QfYzmN3aQ7JnCXLgBWCQZDJ2uGGHuw3Kq7pump`
  - ran: Fortnite2 up to 1.61x  
    CA `Ht6NzHQ2fhsbV8DFBEGuQcWRoTroNcuLrhY8JdNU4wvw`
- falling knife / no higher low: blocked 15, ran 1, dumped 11, flat 3, open 0 (saving losses: keep it)
  - ran: SPSC up to 1.58x  
    CA `EjdrRG2si1FQ3Bme5g6WSYNHJDrsKUrbGB4Z5xaopump`
- thin 5m volume: blocked 8, ran 1, dumped 5, flat 0, open 2 (saving losses: keep it)
  - ran: offer up to 1.85x  
    CA `B4RqTTJu9beiXiZHVPmHQhQ24Vk5bdsG6q8pVgUvpump`
- RugCheck danger: blocked 6, ran 2, dumped 4, flat 0, open 0 (saving losses: keep it)
  - ran: Snowball up to 1.56x  
    CA `9TKbd3VFaMSXsEAicD9JVQWpWwAoLi4fSgWmZL2cpump`
  - ran: Bedlington up to 1.61x  
    CA `6sZYmvbTzXyLe7jr2om3Vmo6UPryLmQUko1Hgj89pump`
- dev share over 1%: blocked 6, ran 2, dumped 4, flat 0, open 0 (saving losses: keep it)
  - ran: Fug up to 1.58x  
    CA `7mSf4uWLkgdkqBfSoxniv5aZ1sDCXCiquJNcisjXpump`
  - ran: FIX6900 up to 1.95x  
    CA `A8MyYW6diXrmg6mBmrX76dAqe8s194utgiAwww8Bpump`

## Daily review (2026-11-29, claude-opus-5-5)
Nothing has a positive edge after costs yet. All 215 settled coins averaged -8.8% net on the simple plan, and costs averaged 9.6%. Before costs that is about +0.8%, which is a coin flip that the $10 fees then eat. The best bucket is FINAL_STRETCH: n=34, 38.2% ran, -3.3% net (about +6.7% before costs). That is one day and 34 coins. The standard error is around ±5 points, so it can't be told apart from zero or from the other setups. The second question has no answer, because the routine model made 0 would-buys in 24h. It said PASS on all 142 coins that reached it, so there are no picks to compare against the coins it passed on. Those 142 passes did slightly worse (-9.9% net) than the 71 coins the code checklist rejected (-5.9%), but the gap is inside the noise.
- finding: Costs are the problem, not picking. Round-trip cost was 9.6–10.0% in every setup. With a +50% target and a -20% stop, a win nets about +40% and a loss about -30%, so the break-even hit rate is about 43%. The observed 'ran' rate is 24.7% overall and 38.2% at best. A $10 position cannot clear that.
- finding: Costs are flat across setups (MIGRATED 9.6, DIP 9.5, FINAL_STRETCH 10.0). The bonding curve and the migrated pools should differ in depth, so the cost is probably mostly fixed fees per transaction, not slippage. If so, it falls roughly in proportion as the position gets bigger.
- finding: By setup: FINAL_STRETCH n=34, 38.2% ran, 26.5% hit 2x, median peak 1.58x, -3.3% net. MIGRATED n=145, 22.1% ran, 14.5% hit 2x, median peak 1.21x, -9.5% net. DIP n=36, 22.2% ran, 72.2% dumped (the worst rate), -11.0% net. DIP's median peak is 1.34x, so dips bounce a little and then die. That fits the falling-knife warning in the soul file.
- finding: By stage: checklist_failed n=71, 28.2% ran, 21.1% hit 2x, -5.9% net. brain_passed n=142, 23.2% ran, 14.8% hit 2x, -9.9% net. On this day neither the code filter nor the brain picked out better coins. The hard lines stay anyway, because they guard against rugs, which this sample barely captures.
- finding: The simple plan throws away the tail. 16.7% of coins hit 2x, and the top runners reached 10.3x, 8.6x, 7.9x, 5.5x and 4.8x, but each one counts as +50% at most. Most highs came late (105–361 minutes after logging). The Artcoin, SIS and GROKSIE runners were brain PASSes. Five runners out of 215 is a cherry-picked list, though, and proves nothing about a rule.
- idea to test: FS_CLEAN: setup == FINAL_STRETCH AND every checklist hard line passes AND 5m volume >= $10k. Judge it on the full week. It needs n >= 100 and a lower 90% confidence bound on net above 0 before it counts as an edge.
- idea to test: EXIT_TAIL: for coins that pass the checklist, compare the simple plan with this exit: stop at -20%, sell 50% at 2x, trail the rest 35% off its peak, close at 6h. Run it per setup. If highs arrive late, the 1.5x cap is the likely reason the sample is net negative.
- idea to test: DIP_GATE: setup == DIP AND drawdown from high between 40% and 60% AND 5m flow ratio (5m volume ÷ hourly pace) >= 1.0 AND buy ratio >= 0.55. Test whether any DIP subset nets above 0. If none does over the week, drop DIP.
- idea to test: YOUNG_MIGRATED: setup == MIGRATED AND age <= 0.5h AND market cap between $30k and $600k AND 5m volume >= $10k, measured over every coin that matches, not only the runners. The control group is MIGRATED with age over 0.5h.
- idea to test: CHASE_AUDIT: re-score the 'near the high / chasing' block with net_pct. If blocked coins net the same as similar coins that were let through, remove the block or loosen it to fire only when drawdown from high is under 10%.

## Rules it changed from results and skips
- 11-02 23:38Z tightened: DIP gate: flow at least 0.7x the hourly pace plus a printed higher low (DIPs 0 for 5 (-$6.70), every one bought before the higher low held (HEXN x2, SIS, Something, Leverhedge). The code line is now aligned to the owner's 0.7x.)
- 11-02 23:38Z dropped: Never-green cut at under 0.92x in the first 10 minutes (It works as a tighter stop than the owner's code-enforced 20%, which I was told not to set. Replaced by a thesis exit (sell when the printed higher low breaks) plus the existing time-based check at minute 10 (under 1.05x with flow under pace).)
- 11-02 23:38Z added: Thesis exit: sell when the printed higher low the entry rested on breaks (HEXN #2, SIS and AAPLCAT all broke the higher low first and then slid through the stop to -27% to -31%. This exit is set by structure, not by a percent.)
- 11-03 02:40Z tightened: Entries above ~$1M mcap (was capped at 7; now a probe at most, and only with a breakout printing) (10 trades above $1M: Something, CATBOT re-entry, FLOAT, HYPERCHAN x2, Leverhedge, PAWCAT, AAPLCAT, ANAKIN x2. Only one closed green, PAWCAT at +0.7%; the rest lost between -3% and -31%. Only FLOAT got past 1.3x, and it gave it all back. This goes below the owner's 7 floor for this band only. 10 samples with one scratch win is the strongest pattern in the book, and on a ~$74 wallet each of these was mostly fees. The floor still stands under $1M.)
- 11-03 02:40Z added: Buy close to the structure: entry within ~12% above the printed higher low, otherwise PASS 'mid-range' (The 20% stop is set by the owner, so I fix the entry instead. The 9 stop exits filled at -59, -38, -36, -27, -31, -30, -31, -31 and -29%, about -35% on average after fees and gaps. HEXN #2, with its invalidation 13% under entry, was the smallest of them. Entering near the level lets the thesis-break exit fire before the price gaps through the hard stop.)
- 11-03 02:40Z dropped: All retired fee/size/minimum-position fragments (The code fee check owns this now (target must pay 3x the round trip, round trip capped at 20% of the position), so per the owner's instruction these are no longer learned rules.)
- 11-03 05:41Z tightened: DIP flow gate set to ≥0.7x hourly pace (owner gate, also the code param) (DIPs 0 for 5, −$6.70. Falling-knife (code) skips: 30 blocked, 5 ran, 22 dumped. The owner's Oct 30 note sets 0.7x.)
- 11-03 05:41Z dropped: All retired fee/size/friction/minimum-position text (Code now enforces the fee check (target ≥3x round trip, round trip ≤20% of the position), so these notes are removed from the rules.)

## Recent lessons
- [2026-10-30 10:53] Expected: HYPERCHAN, the clean flow leader of the HYPE meta at about $2M, would break its 4-hour range and run toward $3M. What happened: it peaked at 1.18x, never broke out, and the 45-minute time stop sold it at 1.05x on market cap, which is still a 4.9% loss after fees. The shallow-band leader rule did its job (clean holders, real flow, no dump), so it stays. What failed was the clock: my written rule is to exit if still under 1.0x at 45 min, but this one closed green on market cap, and a 1.5x move on a $2M coin rarely happens in 45 minutes (V1 talks about small new pairs, V6 about $70k–$11M runners). Next time, for MIGRATED entries above about $1M that are holding their range, give the time stop more room (about 90 min) and still exit if price closes back under the range low. One flat scratch is a sample of one, not a reason to drop the setup.
- [2026-10-30 21:37] Expected PILLSEY, the flow leader in the pump.fun meta at $125k 5m, to break its $414k high toward 1.5x; it peaked at 1.32x, never reached initials, fell back through the -20% stop inside 18 minutes, and the half-hold on review only made the loss bigger (-31%). It sat about 20% under the high, so it passed my pullback rule, but I bought right after a +31% five-minute candle at 4.2x the hourly pace, which is chasing a spike, not buying a pullback (V1, V6), and it fits my "near-high skips mostly dump" data. Next time a coin that is up more than ~25% in the last 5 minutes counts as "chasing" even if it's 20% off the high: wait for that candle to retrace and a higher low to form. And once a trade has hit ~1.3x, an early-shakeout stop review sells all of it instead of trimming half.
- [2026-10-31 19:21] Expected: a clean DIP on the proven Leverhedge original (top 10 at 4.6%, a higher low holding, buys 0.73 of the 5m flow) would retest the $1.71M high, with initials at 1.5x (V1 big buys on a dip, V6/V13 clean holders). What happened: it peaked at 1.28x, just under my 1.3x break-even trigger, then faded, and I used the over-$1M extension to hold past 45 min. The time stop sold it at 76 min at 1.06x mcap, which came out -3.2% after fees. This confirms the time-stop rule and refines the extension: "green on mcap" now means at least 1.08x so the ~5.5% round trip is covered, otherwise exit at 45 min. One near-miss at 1.28x isn't enough data to lower the 1.3x break-even trigger.
- [2026-10-31 22:25] Expected: PAWCAT, the clean cat-meta flow leader 24% off its high, would break the $4.05M high toward ~$5M. What happened: it peaked at 1.11x, never got near the $4.05M break, and the 45-min time stop closed it flat (+$0.07). That fits my shallow-band cap and my "target at least 1.5x" rule: a $3M coin needing a high break plus extension was a slow 1.3–1.6x idea at best. So the rule stays and the stop worked as intended (V1). Next time, on $3M+ migrated coins, rate the trade on how far the first resistance is ($4.05M = 1.32x, under the 1.5x initials target), not on the extension past it, and PASS with blocker "target below initials" unless the break is already happening.
- [2026-11-01 03:30] Expected: BLUE, the flow leader in a 14-coin same-ticker field, would bounce off its 0.618 base 36.6% below the high. Instead it never went green (peak 0.99x), the stop review fired at 11 minutes, and I closed at −29.8%, worse than the −20% stop. That makes 6 of 6 stop reviews closing worse than the stop. This confirms two of my rules. "Confirm the entry": a fib touch with fading pace is a guess, not a printed higher low (V1, V6). "Stop review defaults to SELL": a probe that never went green should be sold at the stop with no review delay. A noted bundle cluster plus fading pace is a PASS, not a probe, because a 14-copy vamp field splits the crowd even for the leader (V1, V3).
- [2026-11-01 05:24] Expected: SIS, the original SpaceX "SI" rebrand coin, to bounce off a higher low at 0.000679 to 1.5x initials, with $42.5k on the 5m at 1.16x pace and clean holders. What happened: it peaked at 1.01x, broke the higher low within 11 minutes, and the stop review read narrative_dead and sold at −31% for −$3.31, which makes DIPs 0 for 5. This confirms my rules that a DIP needs a confirmed higher low and that stop reviews sell at once (V1). It also confirms that a story already half-priced at $760k after $3.2M of 24h volume is a crowd leaving, not arriving, so next time a DIP whose catalyst has already printed (a news rebrand) rates a probe at most until the reclaim above the pullback high prints (V1, V5).
- [2026-11-01 06:19] Expected AAPLCAT, 36% off its $1.8M high with a printed higher-low base, clean holders and $12.6k on the 5m, to retest the peak at about 1.57x. It peaked at 1.01x, broke the 0.000981 higher low, and the "unclear" stop review sold at −31% instead of −20%. That makes 7 of 7 stop reviews closing worse than the stop. This confirms my existing rules rather than adding a new one: the proven band needs 5m at or above the hourly pace and a meta with the crowd still arriving (V1, V6). I bought with pace under the hourly average and a cooling meta, so next time a band entry with flow below pace is a PASS (blocker "flow below pace"), not a probe, and a broken higher low sells right away.
- [2026-11-02 08:22] I expected ANAKIN, the clean 5m-volume leader 34% off its $6.05M high with a 63% buy share, to retest the high for about 1.5x. It never reached 1.05x, the time stop sold it at 0.95x on mcap, and fees plus slippage turned that into −14%. I took the buy share as the bounce and never saw a printed higher low, so the money shape was only half there. The lesson backs my existing rule, not a new ban: a buy share is not a higher low (V1 says big buys on a dip are bullish, but only once they hold a level). Next time a MIGRATED dip buy needs a printed higher low above the hourly low before entry, and the 45-minute time stop did its job by cutting it small.
- [2026-11-02 10:56] I re-entered ANAKIN at $4.49M expecting a breakout through the 0.0043 range high to carry toward a retest of the $6.05M peak. That target was only 1.35x away, so I sized it as a probe. It peaked at 1.08x, failed back into the range and hit the 45-minute time stop at 0.88x for −20%. This was my second loss on the same coin and it backs my existing re-entry rule rather than adding a new one: buying back a coin that already burned me needs it to reclaim its prior high (here the $6.05M peak) with flow at or above pace, and a range-high break 1.35x under that peak is a mid-range entry (V1 plan the exit, V6 only trade when everything lines up).
- [2026-11-02 20:25] I expected Slingoor, a clean MIGRATED leader with $25k of 5m flow at pace and a 0.77 buy share, to retest its $408k high from $304k. It never went green (0.98x peak) and hit the -20% stop in 2 minutes, a -$2.86 probe. My own thesis admitted there was no printed higher low after a peak only 6 minutes old, so this confirms the money-shape rule: buy share and flow are not structure (V1, V6). Next time a MIGRATED pullback with no higher low above the hourly low is a PASS with blocker "no higher low", not a probe. This is one loss, so it adds no new ban beyond the rule I already have.

## Meta right now
The trenches are trading fresh PumpSwap launches, mostly under a day old, with small caps ($33k to $100k) and buy ratios of 0.55 to 0.67 on the stronger names. Two themes repeat: jokes and people (Joe, Meme Guys, BRUH) and animals (WOLF21, wizard cat, depressed cat), plus a Chinese-character cluster (凌龙 Linglong, 大黄, 悟空, 嗑嗑) that is mostly thin or fading, with Linglong the only one with a pulse ($99k cap, $2k 5m). Rising: Joe ($33k, 0.1h old, $51k 5m, 0.60 buys, though all of its hourly volume landed in 5 minutes, which looks like a launch burst or bundle), Taurus (+176% 1h but only $7.2k 5m, so no chase), and WOLF21 at $76k with $11.2k 5m, which is the original; the second WOLF21 at $43k and -33% is a vamp. Fading: depressed cat, wizard cat, Da Huang, 嗑嗑 (0 buys) and fortnite2 (0.18 buys). Setups to research, not buy: Joe as a conviction-5 probe only if holder, dev and bundle checks come back clean and 5m volume holds above $10k on a pullback with buys back above 0.5, with initials at 2x, a -30% stop, and out if 5m volume falls to half its hourly pace; WOLF21 original only if buys flip above 0.5 with volume holding; Linglong on watch until 5m crosses $10k. I'm ignoring the crawler's Cygnus, MoonDoge, POD, KYC and Casinu figures because they aren't in this scan, and the Trump-dinner headlines are not a setup since the TRUMP coin is weakening and isn't in the movers. Paper trading, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- WOLF21: $294,801 1h vol, $76,138 mcap, +36% 1h  
  CA `3SwVWzvaXa7Pure7PdjRAncQrNrej4srVvySpwXHpump`
- Taurus: $145,168 1h vol, $81,824 mcap, +176% 1h  
  CA `CkH6e3fUVPyhkPeG1FQb3VSDrvD9g9U54Vo8xzHMpump`
- STEADY: $102,075 1h vol, $500,792 mcap, +30% 1h  
  CA `AvvXpCVph4PtJ5urfhetPkdZYh8o4uW7CawUA2MK8hFT`
- MemeGuys: $96,778 1h vol, $921,831 mcap, +13% 1h  
  CA `5psLpCxHLBLRQtBA2tCgDjYrqmEtoxvxuPzn85g5pump`
- BRUH: $88,436 1h vol, $11,905,559 mcap, +4% 1h  
  CA `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump`
