# Trencher live report

Updated 2026-12-01T03:06:29Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 355 routine calls and 0 plan-limit hits in 48h
- Watch log: 75 coins being followed, 4400 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 03:05Z: 6 coins, 4 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 03:01Z BRUH (DIP, $13,051,523 mcap, $3,202 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.56x the hour's pace, under 0.6x)  
  CA `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump`
- 03:00Z GROKTIMUS (MIGRATED, $1,791,169 mcap, $2,614 5m vol): PASS at conviction 2, PASS: flow below pace and the first resistance is only 1.3x away. Groktimus is a crowded Optimus-quote meme, and the story is fading. (V1, V6, V13)  
  CA `569Mcff7sfW4C1JryZN67YUYjNfE6zMhX1Sx4co8pump`
- 02:58Z WINSTON (MIGRATED, $211,372 mcap, $2,811 5m vol): PASS at conviction 2, PASS: WINSTON is 74% off its $808k peak with no catalyst, a 1.17x first target, and $2.8k of 5m flow. The story is a cat meme with zero mentions, and the dip rules and the MIGRATED zone rules both block it. Blockers: "drawdown beyond band", "narrative not rising", "target too close". (V1, V6, V13)  
  CA `7Y2CVbnqZRvR5RUvEJ9RQ73fZEfv7ybNcysytAepump`
- 02:58Z PEGE (MIGRATED, $1,173,305 mcap, $98,515 5m vol): PASS at conviction 4, PASS: target too close and no structure near price. The first resistance ($1.38M high) is only 1.17x away on a $1.17M coin, and the nearest printed base is about 130% below entry. Pepe copy in a 5-coin field, +320% in 1h (V1, V6).  
  CA `3SGauSDD9jduJyAnsCHk4x3ssE1DXRn8vFePCmhSpump`
- 02:56Z JIMMY (MIGRATED, $567,678 mcap, $2,124 5m vol): PASS at conviction 3, PASS — 19 coins share the JIMMY ticker and the leader carries a 5.1% bundle cluster inside that field, and it isn't breaking out, it's drifting (split crowd, no breakout). That's a pass (V1, V3, V13).  
  CA `38M2z4UCfZEkUHFzD48vhKQhFhNyRGto8pZbLjNipump`
- 02:32Z Upcember (FINAL_STRETCH, $22,446 mcap, $30,508 5m vol): PASS at conviction 3, PASS. Chasing spike: +71% on 5m, 10% off a $25k peak, no printed higher low, in a 13-copy "upcember" field with a 6.3% bundle cluster (V1, V6, V13).  
  CA `6Sfv6ZyaZfp5MnaGVUjbB32s1rC7uVX8KdbsGehApump`
- 02:26Z LMSM (MIGRATED, $196,607 mcap, $14,791 5m vol): PASS at conviction 3, PASS — 5m flow is 0.43x the hourly pace, the first resistance is only 1.22x away, and the 15m candles show the chart falling about 60%. No printed higher low, no breakout. Vamp field with a fresh site domain that doesn't show the CA. Blocker: flow below pace. (V1, V3, V6)  
  CA `8i7J5P5uix5qEaaWFBaTZJFFrpCh3uNt2SHxiZFfpump`
- 02:23Z Nailong (FINAL_STRETCH, $15,116 mcap, $8,316 5m vol): PASS at conviction 4, PASS. Chasing a spike in a 12-copy Nailong field, no catalyst, and the CA isn't confirmed as the official one. Blocker: "chasing spike" (V1, V6).  
  CA `7B7QjGuTRFQmYanVUo4pPgk5RViZ9WyCgo2QjsGxpump`
- 02:23Z FI (MIGRATED, $687,016 mcap, $34,456 5m vol): PASS at conviction 3, PASS: chasing. FI is 9.4% off a $758k high after a +36% 5m candle at 3.7x hourly pace, and the gaming theme is at 0.52x pace. Blockers: "chasing", "chasing spike", "theme pace". (V1, V6)  
  CA `MASNGHCenfnpkNqeZjDLFVUeHAwvLW2EYxcbppppump`
- 02:14Z GROKTIMUS (MIGRATED, $1,708,941 mcap, $2,226 5m vol): PASS at conviction 2, PASS: flow below pace. GROKTIMUS 5m is $2.2k at 0.41x its hourly pace, and the theme is 20 copies at 0.72x. No higher low printed. Farm-shaped flow, not a bottom. (V1, V6)  
  CA `569Mcff7sfW4C1JryZN67YUYjNfE6zMhX1Sx4co8pump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- near the high / chasing: blocked 37, ran 8, dumped 26, flat 2, open 1 (saving losses: keep it)
  - ran: CAT up to 1.69x  
    CA `9DNMh8nuMLNdR8PhJs7f9nCbU9dL4W8NgYcgNYiCpump`
  - ran: DIGGIT up to 1.65x  
    CA `Awi1MFEbWGAAC7NjmgmxYrQrvuLYPjFeeih72CUCpump`
  - ran: USAID up to 1.74x  
    CA `6KR6dDCF6EVNG5SngWJoNJzUq1HxAi5UgzhtD83npump`
- too new / sniping: blocked 35, ran 6, dumped 29, flat 0, open 0 (saving losses: keep it)
  - ran: Instagram  up to 1.55x  
    CA `6QLbK2hMLStw3JNCRUKEUyLqUFC5V2r6gMqSGcoopump`
  - ran: Retard up to 1.73x  
    CA `4CwyVzRtVc1oVJvADFhDkgr947MPH4USrEeUT3UZpump`
  - ran: CHRISTMAS up to 1.87x  
    CA `AvvmGvMrjKxNfoYoRW6Fk1XkFisEMkrZvujgdvfhpump`
- top 10 over 25%: blocked 28, ran 3, dumped 21, flat 4, open 0 (saving losses: keep it)
  - ran: WOLF21 up to 1.67x  
    CA `9JeNYUpKjJ5cGWq6RySLyTFAQB21HqiecpXrDoXEpump`
  - ran: PUMPLIFE up to 1.55x  
    CA `VA7CMNchpvwUbbixKWUWUBnPMLLhVa2yCeYokcqpump`
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
- flow below pace: blocked 25, ran 4, dumped 19, flat 0, open 2 (saving losses: keep it)
  - ran: MoonJak up to 1.53x  
    CA `AUDb2U3FS2QVd986GArQJDuua3neTjiQShz84Lh6pump`
  - ran: INFINITE up to 1.53x  
    CA `daKZvBEvEvtnX5nhHjoNiuSTWQu5EFWBEJDPkZnm7or`
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
- falling knife (code): blocked 17, ran 3, dumped 13, flat 0, open 1 (saving losses: keep it)
  - ran: Epstein up to 1.87x  
    CA `5TEXzcU9yJwctS2n8aLFLBKwE6dZp3M8SmiY6vd7pump`
  - ran: BOPZOP up to 1.55x  
    CA `2woXqTQ8GwzwRvheTKYpuJGHFfufxNm4sPDSg6UWyfoX`
  - ran: DUCK up to 1.69x  
    CA `7jx6yAoM1EpShvFTeS6YsVAq9Myr3LWGapQERQgHpump`
- falling knife / no higher low: blocked 16, ran 1, dumped 9, flat 3, open 3 (saving losses: keep it)
  - ran: Neil up to 2.03x  
    CA `J3RDKatNJZ8EB53TCW9x8QnedH92NE5zhm1um3Kgpump`
- other: blocked 12, ran 3, dumped 7, flat 0, open 2 (saving losses: keep it)
  - ran: BTC up to 2.14x  
    CA `BymAiEbkUQAarfhb761H9j3G9mBxrSJ9s9rekbSgpump`
  - ran: SHADOWFAX up to 1.77x  
    CA `DCk3qbcPP6oJ9DfGWJzGkraZb66YEg8ZfaFenRZQpump`
  - ran: OHSHIT up to 2.04x  
    CA `Gxnwtfd6txHR5bVmCKcuLGUeFf8iaWu7fCuWU8cxpump`
- bundles over the line: blocked 11, ran 2, dumped 6, flat 3, open 0 (saving losses: keep it)
  - ran: XSTR up to 2.39x  
    CA `AYjZuRK1sdEBE4NhvsD9vrh4FCJVyTWnjvBJGLUtpump`
  - ran: PEELY up to 1.61x  
    CA `83SMZA7f53mqsrM11NMpSeshSj6dtczdrdCk6Whapump`
- RugCheck danger: blocked 11, ran 3, dumped 8, flat 0, open 0 (saving losses: keep it)
  - ran: LINEAGTAVI up to 1.54x  
    CA `DsXq3uztUZ1xuEEWPW5MR4VuPkDGqkAvhSbNJ2Y2pump`
  - ran: SUMI up to 2.46x  
    CA `A8S9fxEkm1Fy17HUT13xNnKvUuSDk5JMn4XkNgfgpump`
  - ran: Winston up to 2.35x  
    CA `7SmWoBpeb1TmAqDsFy5zQkU1nvEJsGu16S3cbDFUpump`
- thin 5m volume: blocked 9, ran 1, dumped 6, flat 1, open 1 (saving losses: keep it)
  - ran: NPC up to 1.62x  
    CA `F1oKTHQRzRmJY9RwbQysxYZTYteRc4mW8iAix43tpump`

## Daily review (2026-11-30, claude-opus-5-5)
Nothing has a positive edge after costs. All 189 settled coins average -8.8% net, and round-trip cost averages 9.8%, so before costs the market slice made about +1%. Fees take all of it. Even the best bucket, FINAL_STRETCH, is -3.2% net on n=26. With an exit of 1.5x or a -20% stop and ~10% cost, you break even only if about 43% of entries reach 1.5x before the stop. FINAL_STRETCH reached 38.5% (10/26), with a rough 95% range of 20–59%, so nobody can call it either way yet. The routine model logged zero would-buys out of 117 coins it researched, so there is nothing to compare against the coins it passed on. Its passes (-10.6% net, median peak 1.17x) did worse than the coins the checklist rejected (-5.8%, median peak 1.41x). That gap is inside the noise and mixes different setups, so it says nothing about the model's judgment yet.
- finding: Costs decide the outcome. Cost per round trip is 9.7–10.1% in every bucket, while gross before costs is about +1% overall (-8.8 net + 9.8 cost). This matches the live result before the pause: $18.83 of the $25.79 loss was fees and slippage. With +50/-20 exits, net per coin ≈ 70×p − 30, where p is the share hitting 1.5x first, so p must be at least about 43%.
- finding: DIP is the clearest loser and is negative even before costs. n=29, ran 6.9% (2 coins), dumped 75.9%, net -20.9%, about -11% gross. It is the only setup where the sample is big enough to say it's bad, not just unproven.
- finding: FINAL_STRETCH is the least bad: n=26, ran 38.5%, hit 2x 26.9%, net -3.2%, about +6.9% gross. But SOLBRO (16x) and DUCK (10.7x) are in it. Each counts as about +40% under the simple plan, and without them the bucket is about -6.8% net. Two coins carry the result.
- finding: MIGRATED is the bulk: n=134, ran 27.6%, net -7.2%, about +2.5% gross. That is not enough to beat costs.
- finding: The checklist does not yet sort for better outcomes. Rejects: n=72, ran 27.8%, hit 2x 26.4%, net -5.8%. Passes the model then declined: n=117, ran 24.8%, hit 2x 16.2%, net -10.6%. The gap is about 5 points, against a standard error of roughly 4–5 points, and the setup mix differs between the two groups. Treat it as unresolved.
- idea to test: Suspend DIP: setup==DIP → skip. Before anything comes back, run this on the full week: within DIP, check whether the subset with drawdown 40–55% AND 5m volume ≥ 1h average pace AND buy ratio ≥ 0.55 has gross return above its cost. If not, retire DIP.
- idea to test: Test FINAL_STRETCH alone, then FINAL_STRETCH with 5m volume ≥ $10k AND buy ratio ≥ 0.55 AND mcap $10k–$40k. Accept only if the share reaching 1.5x before -20% clears 43% with n ≥ 60, and the result holds after removing the top 2 coins.
- idea to test: Test a second exit next to the simple plan on the same coins: sell half at 2x, trail the rest 35% from peak, hard stop -20% and a 6h time stop. Count any stop crossed between samples at the next sample's price, not -20%. Recheck after fixing the peak sampling noted under data issues, or tail gains will be overstated.
- idea to test: Cost gate: skip if the estimated round-trip cost for this coin is over 6%. Test first whether per-coin cost varies at all. If it is flat at about 10%, no entry filter fixes it, and position size or venue is the lever, within the risk budget.
- idea to test: Split checklist_failed by reason into soft rejects (too new, near the high, flow below pace, thin 5m volume) and hard rejects (hard lines). Measure soft-rejected coins under the tail-capturing exit only, keyed on age ≤ 0.5h AND mcap ≤ $50k AND 5m volume ≥ $10k. Hard lines stay hard whatever the result.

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
The meta is split, not one story. The trenches are running a frog/animal pump (Pepe Doge, PEGE, 1h old, $1.0M mcap, +264% in 1h, $111k 5m, 72% buys) and a fresh-launch calendar joke (Upcember, 12 min old, $21k mcap, $30k 5m, 59% buys, still on the pump.fun curve). Gaming and AI are fading: Fortnite Infinite is down 99.6% in 1h with zero 5m volume on the scan, Groktimus has 22% buys, EMMA AI is $117 on 5m, and the person-name coins (Elon Boca, Solana Man, Jimmy) are all under $3k on 5m. The crawler's Infinite ($118k 5m) and Winston figures don't match this scan, and its pork, LMSM and monkey coins aren't in it, so I'm not using them. Setups to research, no entries yet: PEGE only on a pullback that holds 5m volume above $10k with buyers stepping back in, with the stop under the pullback low; Upcember as a Final Stretch watch for the pre-bond dump, where 5m volume at about 1.5x market cap is a bundle-or-farm question to answer before any buy (V13). Holder, dev and bundle checks are open on both.

## Moving most in its scans, last 30 min (1h volume)
- PEGE: $1,109,503 1h vol, $1,015,376 mcap, +264% 1h  
  CA `3SGauSDD9jduJyAnsCHk4x3ssE1DXRn8vFePCmhSpump`
- der: $108,734 1h vol, $4,454 mcap, -33% 1h  
  CA `EhjFw3uP8jiB3iG8v8gdPDPDbRqp8HFPP38qsn1opump`
- BRUH: $68,613 1h vol, $13,021,533 mcap, -6% 1h  
  CA `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump`
- GROKTIMUS: $39,861 1h vol, $1,791,169 mcap, +5% 1h  
  CA `569Mcff7sfW4C1JryZN67YUYjNfE6zMhX1Sx4co8pump`
- WINSTON: $38,068 1h vol, $211,372 mcap, +18% 1h  
  CA `7Y2CVbnqZRvR5RUvEJ9RQ73fZEfv7ybNcysytAepump`
