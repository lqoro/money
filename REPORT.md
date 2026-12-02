# Trencher live report

Updated 2026-12-02T19:12:41Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 395 routine calls and 20 plan-limit hits in 48h
- Watch log: 72 coins being followed, 4448 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 19:11Z: 3 coins, 3 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 19:11Z PRESS (MIGRATED, $243,070 mcap, $14,024 5m vol): PASS at conviction 3, PASS: chasing. PRESS is sitting 1.2% under its 24h high after a ~3.6x run off the hourly low, with no printed higher low and a 0.3-day-old "platform" coin in a crowd of same-ticker copies. Farm-shaped until proven otherwise (V1, V6, V13).  
  CA `12QViARZuCwnvpKxMf7LnWrHVrnwHoKNV8KJhH6wpump`
- 19:09Z Anything (MIGRATED, $91,723 mcap, $128,889 5m vol): PASS at conviction 3, PASS — 5.5 minutes old, up 95% on 5m, no higher low printed, and the checklist's own warnings (LARP tech claim, top 10 at 20.4%, four copies of the ticker). Blockers: too new, chasing spike, no higher low (V1, V6, V13).  
  CA `G7XKxzFotnBDhScoy26QKk2fvVxaBgPunUmZaWmjpump`
- 19:08Z BRUH (DIP, $9,026,647 mcap, $3,202 5m vol): PASS at conviction 3, PASS: no printed higher low, the first resistance is only 1.25x away at a $9M cap, and it's one of 8 copies with no catalyst. Blocker: "target too close" (V1, V6).  
  CA `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump`
- 19:06Z SI (MIGRATED, $436,412 mcap, $14,841 5m vol): REJECT, Top 10 hold 25.5% ex-pool (>25%) (V13)  
  CA `Fpgb1DYdckDavGYn5qdHygj35wx3yTgeFcnwcp1Xpump`
- 19:03Z HOLD (FINAL_STRETCH, $20,618 mcap, $55,890 5m vol): PASS at conviction 2, PASS: blocker "split crowd". HOLD is a 6-copy vamp field, this CA isn't the volume leader, and it's ~4 minutes old and up 118% on 5m. Not a buy (V1, V3, V6).  
  CA `9Kt91JdPFEMywBf5TrxqAmqNb41GftJKca2vf9Lqpump`
- 18:56Z TOY (FINAL_STRETCH, $20,181 mcap, $42,395 5m vol): PASS at conviction 3, PASS — 3-minute-old TOY, up 866%, sitting 3.8% under its own peak, one of 22 same-ticker copies. That's a spike in a vamp field, not a setup (V1, V3, V6).  
  CA `51ornwFWNXxgXe8o2vUaVA2iGBnnJeh13xWjWayRpump`
- 18:50Z MUSKDI (MIGRATED, $57,755 mcap, $2,318 5m vol): PASS at conviction 2, PASS: chasing a spike at the top of a 35-minute-old migration, 5m flow at 0.62x pace, and five same-name copies splitting the crowd. Farm-shaped until proven otherwise. (V1, V6, V13)  
  CA `7FTXtipUx2wjSSEwzAgHLRrKxEtJsEipX4qj4nfcpump`
- 18:48Z TAILINU (MIGRATED, $233,845 mcap, $14,802 5m vol): PASS at conviction 3, PASS: flow below pace (0.79x theme hourly), no printed higher low, no catalyst. Seven copies, 15.2% top-10, and a site five hours old. (V1, V6, V13)  
  CA `CpE8YoD6XcjEDrmx8bsDW6yeVekX9JGVLvugCdq7pump`
- 18:45Z charitypump (FINAL_STRETCH, $15,341 mcap, $66,012 5m vol): PASS at conviction 3, PASS: charitypump is a 3-minute-old pump.fun coin up 175% in 5m on 12x pace, with no printed higher low, no buzz, and a site that says "CA: soon". Blocker "chasing spike". (V1, V3, V6)  
  CA `9RDrQtW5Sit8F5QwXL627cbQhVSydMmbmj1epg1oYBed`
- 18:44Z GROKAMI (MIGRATED, $82,966 mcap, $43,608 5m vol): PASS at conviction 3, PASS: too new, a bottom-buy with no catalyst, and a 20-copy Grok vamp field. The spike is still bleeding off (V1, V6).  
  CA `9myCGHyL53dbfFtoq2r8coNsTTHeqYMo39UFiCn34QKx`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- too new / sniping: blocked 40, ran 5, dumped 33, flat 1, open 1 (saving losses: keep it)
  - ran: XORA up to 2.03x  
    CA `BPNCGPfnMTSArNr6crkfCZCz2VtSq3dJeCtDqLoxpump`
  - ran: KYBER up to 2.42x  
    CA `Bbf7uG4gT29dizTwWxuq2hBfuy7FpV9wjPbaboXhpump`
  - ran: pumpshire up to 1.61x  
    CA `55WCm2xG7J9PaxiSVXZaD3ni7pwBe1R5Xs3Mz7XSpump`
- near the high / chasing: blocked 33, ran 6, dumped 23, flat 1, open 3 (saving losses: keep it)
  - ran: Nailong up to 1.59x  
    CA `7B7QjGuTRFQmYanVUo4pPgk5RViZ9WyCgo2QjsGxpump`
  - ran: AI up to 1.64x  
    CA `ckwRoLEdVfFPXNNcKDHvQExg4cfJao9hnTDoFFwzwzJ`
  - ran: RIPBUFFETT up to 1.86x  
    CA `DS9sHSUWFmmgA7kGCAcx4dGebiejMJezttowTxykpump`
- top 10 over 25%: blocked 31, ran 6, dumped 22, flat 2, open 1 (saving losses: keep it)
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
  - ran: EMMA up to 1.51x  
    CA `5uuSiadvZCPZtCzy78ufJD8yw1hxH2JEDp1ychUHpump`
  - ran: MOGYEAR up to 1.97x  
    CA `2rC8DDDcLAxQbuVDBZ8ig2ZdCdikFc3HGfgrPiWppump`
- other: blocked 26, ran 5, dumped 19, flat 2, open 0 (saving losses: keep it)
  - ran: Haruka  up to 3.35x  
    CA `DLesGgM3CobABAg8PfVYu94ZPQo16Sq5pKhe4SkGpump`
  - ran: snowfall up to 2.16x  
    CA `CNKLwx7pgAvigMfFrpFySHqrERnTLwxtejCuZDoXpump`
  - ran: Mochi up to 1.66x  
    CA `8PyhAGhAHteFapBDD5pLyhMXvmBjQEHaGCF434fhpump`
- flow below pace: blocked 25, ran 6, dumped 16, flat 0, open 3 (saving losses: keep it)
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
  - ran: FI up to 1.54x  
    CA `MASNGHCenfnpkNqeZjDLFVUeHAwvLW2EYxcbppppump`
  - ran: CHRISTMAS up to 1.53x  
    CA `Er82mfs7tXAQoDbWssA43QoFNAZ7TWQw4GMdAG2jpump`
- falling knife (code): blocked 25, ran 3, dumped 21, flat 0, open 1 (saving losses: keep it)
  - ran: PURRPS up to 1.8x  
    CA `GbuhekGvycxR6e5wCwMx9s8VwrZJt67UXDcT1M5Epump`
  - ran: SI up to 2.8x  
    CA `1CzTFc8HJrp3nsxwFySjiycHATyZAsJVkJnsALkpump`
  - ran: Warren up to 1.61x  
    CA `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4`
- RugCheck danger: blocked 24, ran 6, dumped 18, flat 0, open 0 (saving losses: keep it)
  - ran: Winston up to 2.35x  
    CA `7SmWoBpeb1TmAqDsFy5zQkU1nvEJsGu16S3cbDFUpump`
  - ran: DI up to 1.6x  
    CA `FA2cSNtL4W3dgbWK6NXuVzwJAtfNdRJnPEX5BFznpump`
  - ran: DELULU up to 1.58x  
    CA `6RGaPtSQSHCaqmU7k9sQZCVfTDqE5yyuqiJoi6tapump`
- bundles over the line: blocked 16, ran 0, dumped 12, flat 2, open 2 (saving losses: keep it)
- falling knife / no higher low: blocked 9, ran 1, dumped 4, flat 2, open 2 (saving losses: keep it)
  - ran: XmAss up to 2.07x  
    CA `C3JAbNhxgfW2fvLmTubdGTYMHmUmzdQSYW2CFYfUpump`
- thin 5m volume: blocked 9, ran 2, dumped 4, flat 2, open 1 (saving losses: keep it)
  - ran: boofet up to 1.58x  
    CA `72kEGEqtb7qib2j1YmQGLDkmYtroXL6fGTXNJDnXpump`
  - ran: PVE up to 1.64x  
    CA `647cdm8RAxJdohzsP7ichDUev8WBkP7Rfv3LHbTCpump`

## Daily review (2026-12-02, claude-opus-5-5)
Nothing has a positive after-cost edge. All 247 settled coins netted -10.1% under the simple plan, against an estimated 9.8% round-trip cost, so before costs the result is about -0.3%: a coin flip that the fees then lose. All three setups sit between -8.8% and -10.7% net and roughly 0% gross. The spread of outcomes gives a standard error of about 2 points on the full set and about 5 points on FINAL_STRETCH (n=34). Duplicate rows also make the real sample smaller than 247. No setup can be told apart from another, and none is close to the roughly +10 points of gross edge needed just to break even at $10 size. The would-buy question can't be answered because the routine model made zero would-buys in 24h. The 131 coins it passed on did no worse than the 104 checklist failures (-8.4% vs -10.7% net, inside the noise). It passed on every one of the top 5 runners, including RIPBUFFETT logged three times at 8.7x–81.7x.
- finding: Costs are the whole loss. Overall: n=247, 23.1% ran, 59.9% dumped, net -10.1%, cost 9.8%, so about -0.3% before costs. This matches the live record (22 trades, $18.83 of the $25.79 loss was fees and slippage). At $10 a trade, the fixed fees take more than the price action does.
- finding: The setup results agree with the simple-plan arithmetic (0.50×ran − 0.20×dumped ≈ gross). FINAL_STRETCH: n=34, 29.4% ran, 67.6% dumped, about +1.2% gross, -8.8% net. DIP: n=44, 22.7% ran, 52.3% dumped, about +0.9% gross, -8.9% net. MIGRATED: n=169, 21.9% ran, 60.4% dumped, about -0.9% gross, -10.7% net. FINAL_STRETCH runs more often, but it also dumps the most. On 34 rows that is noise.
- finding: Break-even is far off. At about 10% cost and about 60% dumped, the 1.5x/-20% plan needs a run rate near 44%. The best bucket is at 29%.
- finding: The routine model's passes did not beat the checklist rejects. brain PASS: n=131, 25.2% ran, 22.9% hit 2x, 61.1% dumped, net -8.4%. Checklist failed: n=104, 22.1% ran, 19.2% hit 2x, 54.8% dumped, net -10.7%. The checklist split doesn't separate outcomes in this window either. The hard lines stay anyway; they are there to avoid rugs, not to raise the average.
- finding: The fat tail came from one meta: 4 of the top 5 runners were Buffett-death coins. RIPBUFFETT (DS9s…) was logged 3 times, at 49.5k mcap aged 0.43h (81.7x), 93k aged 1.19h (43.4x) and 465k aged 1.95h (8.7x). R.I.P-Buffett (9dAg…) did 11.8x from 59.5k. Even the 465k entry ran. The copycats were mixed: BUFFET dumped to 0.44x, Warren reached 1.61x, boofet 1.58x. The brain said PASS on all of them, and the summary doesn't say why.
- idea to test: Cost gate (test first, it is the biggest lever): only count coins whose estimated round-trip cost is at or below 5% at the planned size. Compare ran%, dumped% and net against the rest to see whether deeper pools keep their run rate.
- idea to test: Size sensitivity: re-run the simple plan with the cost model at $20 and $30 per buy. If the fees are mostly fixed, net should improve by several points; if the pools are thin, slippage will eat it. This is only a test; it doesn't raise risk per conviction.
- idea to test: Runner exit, compared with 1.5x sell-all on the same rows: sell half at 2x, trail the rest at -40% from peak, hard stop -20%, time stop at 6h. Report it with and without the Buffett CAs so one meta can't carry the result.
- idea to test: Fresh-migration window: setup=MIGRATED AND age ≤ 2h AND mcap 30k–150k AND 5m volume ≥ $10k AND buy ratio ≥ 0.55 AND checklist passed. Compare with MIGRATED rows older than 2h.
- idea to test: FINAL_STRETCH flow filter: setup=FINAL_STRETCH AND 5m volume ≥ $10k AND flow ratio ≥ 1.0 (5m pace at or above the hourly pace) AND buy ratio ≥ 0.55. Test whether the 29% run rate holds and whether dumps fall below 50%.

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
Meta from the raw scan_movers data: dog/inu animal names and Grok/AI-name coins are where the volume and buyers are, while fresh joke launches are fading. Inu coins are rising: Speed Inu (SI, pumpswap, $358k cap, $293k 5m, 62% buys, +259% 1h) and Tailinu ($252k cap, 75% buys, $12.7k 5m). The Grok cluster is mixed: GROKAMI (9myCG..., pumpswap, $83k cap, $43.6k 5m, 58% buys) is live, GROKLET is dead, and GORK (pumpfun, $12.6k cap, $50k 5m) is too new to call; several CAs sharing one name is a vamp pattern to check. Charitypump.com shows $67k 5m on a $16k cap, but all of it landed in the last 5 minutes, which looks like bot or wash flow until proven otherwise, and Titcoin, Appy and CatBoy (flat at $2.1M) are fading. The crawler's BUFFETT, ishoespeed and KINDNESS figures don't appear in the raw scan, so I'm ignoring them, and no Trump-dinner coin is on the movers, so I'm trading the trenches, not the news. Setups to research, with holder, dev and bundle checks before any entry: SI first, then Tailinu and GROKAMI 9myCG; GORK and charitypump are New Pairs-range and too thin to size. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- SI: $730,540 1h vol, $451,997 mcap, +353% 1h  
  CA `Fpgb1DYdckDavGYn5qdHygj35wx3yTgeFcnwcp1Xpump`
- GROKAMI: $506,126 1h vol, $82,966 mcap, +192% 1h  
  CA `9myCGHyL53dbfFtoq2r8coNsTTHeqYMo39UFiCn34QKx`
- TAILINU: $223,487 1h vol, $251,614 mcap, +57% 1h  
  CA `CpE8YoD6XcjEDrmx8bsDW6yeVekX9JGVLvugCdq7pump`
- PRESS: $199,220 1h vol, $243,070 mcap, +114% 1h  
  CA `12QViARZuCwnvpKxMf7LnWrHVrnwHoKNV8KJhH6wpump`
- MOONDOG: $168,225 1h vol, $1,393 mcap, -99% 1h  
  CA `Cx5GUbRNhtwux8P8YCRD5wfmnUeUKuvss7yPQAKBpump`
