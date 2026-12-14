# Tidepool Crowd Banker

![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)
![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/basecil/pump-fun-6h-sprint-dec14/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/basecil/pump-fun-6h-sprint-dec14/reward.svg)

Entry for the make.fun bounty
[Pump.fun 6H Paper Sprint (Dec 14): Free Entry, Top 10 Paid](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2).

A deterministic paper-trading bot for the `pumpfun-replay` harness. It
enters only mature bonding curves (39-85 SOL real reserve) showing a
fast crowd push — price up 35-65% over the last 8 trades with broad
non-creator buying and real net inflow — pyramids into re-confirmed
strength, and banks runners outright at +40% behind a 12% trailing
stop. A second-wave dip signal was built and graded for this sprint
and removed: it dragged dev PnL down and doubled fees. Cheap probes
on liquid curves guarantee the 20-coin round-trip guardrail. No
clock, no randomness, no network: every decision comes from the
replay batch, its slot, and curve state.

Run: `node main.ts` under the make.fun replay harness
(`vendor/makefun-bot.ts` is the kit's bot shim).
