# Trencher live report

Updated 2026-12-02T01:32:00Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 372 routine calls and 20 plan-limit hits in 48h
- Watch log: 103 coins being followed, 4211 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 01:31Z: 4 coins, 3 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 01:31Z XmAss (MIGRATED, $84,018 mcap, $12,351 5m vol): PASS at conviction 3, PASS — chasing a +60% five-minute spike 77% off a 24h peak, with no printed higher low, theme pace at 0.59x, and a 9-day-old domain. Blocker: "chasing spike" (V1, V6, V3).  
  CA `C3JAbNhxgfW2fvLmTubdGTYMHmUmzdQSYW2CFYfUpump`
- 01:30Z RIPBUFFETT (MIGRATED, $465,674 mcap, $9,537 5m vol): PASS at conviction 2, PASS: chasing, 5.6% off a +1430% 24h spike, and the Buffett field is 22 copies with Warren leading. Blocker: "chasing" (V1, V6).  
  CA `DS9sHSUWFmmgA7kGCAcx4dGebiejMJezttowTxykpump`
- 01:29Z Forever (MIGRATED, $207,975 mcap, $60,060 5m vol): REJECT, Bundles: 3 linked wallet cluster(s) hold 21.2% of supply (>20%) (V17)  
  CA `E8cEaZfMmAfapcf1dPWYNQkJnuQJY8CVJiKbhiZcpump`
- 01:26Z DIGS (MIGRATED, $306,845 mcap, $2,373 5m vol): REJECT, Bundles: 10 linked wallet cluster(s) hold 100.0% of supply (>20%) (V17)  
  CA `9QT8K685Hrae4k11dhGXirdtpfAaimExtyfwt8cPpump`
- 01:26Z INUMAS (FINAL_STRETCH, $16,995 mcap, $5,232 5m vol): PASS at conviction 3, PASS. Word-copy field of 29 with no catalyst, 5m at $5.2k, top 10 at 16.8%. Blocker: "crowded meta, no catalyst" (V1, V6, V13).  
  CA `CJgMKV9N5Uajtdb67tSKF4KemUUQAqYeF6kbk8EUpump`
- 01:25Z BRUH (DIP, $8,922,554 mcap, $2,038 5m vol): PASS at conviction 2, PASS. Bottom buy with no catalyst, sellers at 74% of 5m flow, $8.9M cap with no room. Blocker: "no catalyst / narrative not rising" (V1, V6).  
  CA `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump`
- 01:23Z AMCF (FINAL_STRETCH, $15,714 mcap, $3,260 5m vol): PASS at conviction 3, PASS: $3.3k 5m volume under the $10k bar, 4-day-old domain with no CA on its site, and no rising narrative or catalyst for a bottom buy. Blocker: "no catalyst" (V1, V3, V6).  
  CA `3FEeoXNPSEGpqxqHR8ZndfnW4PefWqv9sX1mEJFhpump`
- 01:22Z CatBoy (MIGRATED, $640,084 mcap, $5,499 5m vol): PASS at conviction 2, PASS: 5m flow at 0.1x the hourly pace and sellers outnumber buys. Attention has left, so this is a falling knife, not a dip (V1, V6).  
  CA `7u5N2a6aRjL3EpmvFp5LL7dNBHqeC6EAhZ6MMsUspump`
- 01:21Z boofet (FINAL_STRETCH, $18,122 mcap, $3,242 5m vol): PASS at conviction 2, PASS — $3.2k 5m at 0.47x pace, down 25% with no printed higher low, and a 12-copy Warren Buffett field where RIP Warren Buffett holds the volume. Blocker: flow below pace, split crowd, bottom-buy gate failed. (V1, V3, V6)  
  CA `72kEGEqtb7qib2j1YmQGLDkmYtroXL6fGTXNJDnXpump`
- 01:19Z OKCAT (FINAL_STRETCH, $18,328 mcap, $24,334 5m vol): PASS at conviction 2, PASS: chasing spike. OKCAT is 2 minutes old, up 170% on the hour with 12x hourly pace, and its website doesn't show this CA (V1, V6, V13).  
  CA `5czTDnXLpQDBjSgpR1A9uMCCcopazs74QUnSKwMJpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- too new / sniping: blocked 40, ran 8, dumped 31, flat 0, open 1 (saving losses: keep it)
  - ran: Instagram  up to 1.55x  
    CA `6QLbK2hMLStw3JNCRUKEUyLqUFC5V2r6gMqSGcoopump`
  - ran: Retard up to 1.73x  
    CA `4CwyVzRtVc1oVJvADFhDkgr947MPH4USrEeUT3UZpump`
  - ran: CHRISTMAS up to 1.87x  
    CA `AvvmGvMrjKxNfoYoRW6Fk1XkFisEMkrZvujgdvfhpump`
- top 10 over 25%: blocked 31, ran 5, dumped 22, flat 1, open 3 (saving losses: keep it)
  - ran: PUMPLIFE up to 1.55x  
    CA `VA7CMNchpvwUbbixKWUWUBnPMLLhVa2yCeYokcqpump`
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
  - ran: EMMA up to 1.51x  
    CA `5uuSiadvZCPZtCzy78ufJD8yw1hxH2JEDp1ychUHpump`
- near the high / chasing: blocked 27, ran 3, dumped 20, flat 2, open 2 (saving losses: keep it)
  - ran: HOLDMAS up to 1.77x  
    CA `BLwKNANhasAnxSSBTy5ZxGMT9vs2M8WRXvt9CEUgpump`
  - ran: CASHBULL up to 1.56x  
    CA `DpbR6Z5anp3rTGsjYBkUCbZjHb1T3W2SMjrsZrKppump`
  - ran: Nailong up to 1.59x  
    CA `7B7QjGuTRFQmYanVUo4pPgk5RViZ9WyCgo2QjsGxpump`
- falling knife (code): blocked 25, ran 3, dumped 20, flat 0, open 2 (saving losses: keep it)
  - ran: DUCK up to 1.69x  
    CA `7jx6yAoM1EpShvFTeS6YsVAq9Myr3LWGapQERQgHpump`
  - ran: PURRPS up to 1.8x  
    CA `GbuhekGvycxR6e5wCwMx9s8VwrZJt67UXDcT1M5Epump`
  - ran: SI up to 2.8x  
    CA `1CzTFc8HJrp3nsxwFySjiycHATyZAsJVkJnsALkpump`
- flow below pace: blocked 24, ran 3, dumped 17, flat 0, open 4 (saving losses: keep it)
  - ran: INFINITE up to 1.53x  
    CA `daKZvBEvEvtnX5nhHjoNiuSTWQu5EFWBEJDPkZnm7or`
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
  - ran: CHRISTMAS up to 1.53x  
    CA `Er82mfs7tXAQoDbWssA43QoFNAZ7TWQw4GMdAG2jpump`
- other: blocked 19, ran 6, dumped 11, flat 0, open 2 (mixed)
  - ran: OHSHIT up to 2.04x  
    CA `Gxnwtfd6txHR5bVmCKcuLGUeFf8iaWu7fCuWU8cxpump`
  - ran: Haruka  up to 3.35x  
    CA `DLesGgM3CobABAg8PfVYu94ZPQo16Sq5pKhe4SkGpump`
  - ran: snowfall up to 2.16x  
    CA `CNKLwx7pgAvigMfFrpFySHqrERnTLwxtejCuZDoXpump`
- bundles over the line: blocked 16, ran 2, dumped 11, flat 1, open 2 (saving losses: keep it)
  - ran: XSTR up to 2.39x  
    CA `AYjZuRK1sdEBE4NhvsD9vrh4FCJVyTWnjvBJGLUtpump`
  - ran: PEELY up to 1.61x  
    CA `83SMZA7f53mqsrM11NMpSeshSj6dtczdrdCk6Whapump`
- RugCheck danger: blocked 15, ran 4, dumped 10, flat 0, open 1 (saving losses: keep it)
  - ran: SUMI up to 2.46x  
    CA `A8S9fxEkm1Fy17HUT13xNnKvUuSDk5JMn4XkNgfgpump`
  - ran: Winston up to 2.35x  
    CA `7SmWoBpeb1TmAqDsFy5zQkU1nvEJsGu16S3cbDFUpump`
  - ran: DI up to 1.6x  
    CA `FA2cSNtL4W3dgbWK6NXuVzwJAtfNdRJnPEX5BFznpump`
- falling knife / no higher low: blocked 12, ran 2, dumped 6, flat 2, open 2 (saving losses: keep it)
  - ran: Neil up to 2.03x  
    CA `J3RDKatNJZ8EB53TCW9x8QnedH92NE5zhm1um3Kgpump`
  - ran: OFFCUT up to 1.52x  
    CA `Debu7uyAvPXCugLVR9p8UPfhnP3iMiEw63dJJfBNpump`
- crowd leaving / fading volume: blocked 8, ran 0, dumped 7, flat 0, open 1 (saving losses: keep it)

## Daily review (2026-12-01, claude-opus-5-5)
Nothing has a positive after-cost edge. All 193 settled coins average -11.0% net on the simple plan, and every setup and every stage is negative. Before costs the price result is about -1.1% (−11.0 net plus 9.9 cost), so it is basically zero. The roughly 10% round-trip cost on a $10 buy is what loses the money, and it fits the $18.83 fees vs $6.96 price split from the 22 real trades. With 193 samples the overall loss is solid (about −11 ± 4 at 95%), but splits under n=40 (DIP 23, FINAL_STRETCH 34) are noise. The routine model made zero would-buys in 24h, so its buys can't be compared with its passes. The coins it passed on ran a bit more often than the ones the checklist failed (23.5% vs 18.3%), but net was the same (−10.8 vs −10.4), and that 5-point gap is within noise.
- finding: Break-even math: with 1.5x take-profit, −20% stop and 9.9% cost, a winner nets about +40 and a loser about −30, so you need about 43% winners. Observed: 20.2% ran and 61.7% dumped (n=193). No setup gets within 20 points of that.
- finding: MIGRATED (n=136): 21.3% ran, 59.6% dumped, median peak 1.2x, net −10.0%. It's the biggest bucket and is costs-bound like everything else.
- finding: FINAL_STRETCH (n=34) is the worst: 79.4% dumped, net −16.6%, hit 2x 11.8%. Consistent with V1's warning that most never bond.
- finding: DIP (n=23) has the best net, −8.8%, and the highest median peak at 1.31x, but only 4.3% hit 2x (1 coin). Small dips, rarely runners. n is too small to rank it above MIGRATED.
- finding: All 5 top runners are MIGRATED coins aged under 15 minutes at log time (1 to 15 min), mcap $32k–$403k: INFINITE 12.96x, LMSM 6.66x, geeg 5.40x, PEGE 4.43x, INFINITE (second CA) 3.79x. The model passed on 4 of them and the checklist blocked the fifth. This is the right tail picked after the fact. The 'too new / sniping' block (33 coins, 7 ran, 25 dumped) shows young coins mostly die too.
- idea to test: Fresh migration: setup=MIGRATED AND age_hours ≤ 0.25 AND 30k ≤ mcap ≤ 250k AND checklist passed. Compare net against all MIGRATED under both exit plans. This idea comes from the survivor list, so it has to stand up on the full week, not just the top 5.
- idea to test: Exit plan variant: on MIGRATED, sell at 2x (or sell half at 2x and trail the rest) with a −20% stop, versus the 1.5x/−20% plan. Use the order of high and low in the samples, not just max_x. Break-even needs about 25% of coins hitting 2x before the stop.
- idea to test: Cost gate: only count coins whose estimated round-trip cost is ≤ 5–6% (liquidity or pool depth as the proxy). Check whether the cheap-to-trade part of the pool has a positive net. If even that part is negative, the problem is the $10 size, not coin selection.
- idea to test: Drop FINAL_STRETCH entirely (setup != FINAL_STRETCH). Check whether the remaining pool's net improves on the week's data (24h result: −16.6% vs −10.0%).
- idea to test: V6 recon floor: setup=MIGRATED AND mcap ≥ 70k AND 5m volume ≥ 10k versus mcap 30–70k. Tests whether the guide's $70k floor separates outcomes.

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
Trencher: The trenches are running Warren Buffett and investor-name clones (RIP Warren Buffett/BUFFETT, BUFFETTCOIN, MungerCoin, R.I.P-Buffett, woren boofet, Warren Currency), with a second theme of cute cat and animal launches (OKCAT, CatBoy, DUMBO) and a third of joke and pop-culture names (Automated Memecoin Factory, Fortnite Inu). Rising: the fresh name clones under an hour old, with OKCAT at 0.0h and +170%, boofet +309% and R.I.P-Buffett +259% in an hour. Fading: BUFFETTCOIN -84%, BUFFETT -44%, the old migrated coins (BRUH at $8.8M with $876 of 5m volume, CBUCKS at 1,350h), and Amazon Inu, whose scan shows +73% in 1h. The crawler's meta summary contradicts the scan (it gives RIP Warren Buffett a $352k cap, $89k 5m and +277%, and says Amazon Inu is -57%), so I'm trusting the scan numbers and treating the summary as unreliable. The Trump dinner and holiday news isn't in the movers, so I'm not trading off it. Setups to research: Warren Currency (Raydium, 1.9h old, $514k cap, $27k 5m, 64% buys, +33% in 1h) passes the MIGRATED gate; buy only on a pullback that holds volume, with the stop under the pre-pump base and conviction capped at 5 until holder and bundle checks come back clean. R.I.P-Buffett ($109k, $25k 5m) is a pullback-only watch after a +259% hour. MungerCoin is a pass for now, since its 5m buys are 45% and sellers lead. Also a pass: OKCAT and the other fresh pump.fun launches, which are too young and far from bond, and AMCF, which has only $2.7k of 5m volume. The Buffett names are a real person with an unverified death angle and a dozen copycats, so the original is whichever holds the volume (V1, V3, V6).

## Moving most in its scans, last 30 min (1h volume)
- Warren: $1,223,196 1h vol, $513,542 mcap, +33% 1h  
  CA `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4`
- CatBoy: $639,788 1h vol, $605,676 mcap, +82% 1h  
  CA `7u5N2a6aRjL3EpmvFp5LL7dNBHqeC6EAhZ6MMsUspump`
- Forever: $525,640 1h vol, $203,858 mcap, +503% 1h  
  CA `E8cEaZfMmAfapcf1dPWYNQkJnuQJY8CVJiKbhiZcpump`
- BUFFETTCOIN: $252,352 1h vol, $35,577 mcap, -84% 1h  
  CA `4bv1Vy4rsEeJJywDi4Ho59otbrG24Wj4N1KhAU3Npump`
- XmAss: $250,812 1h vol, $81,940 mcap, -56% 1h  
  CA `C3JAbNhxgfW2fvLmTubdGTYMHmUmzdQSYW2CFYfUpump`
