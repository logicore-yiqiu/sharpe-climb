# Lean further in the joint step

Lower the joint step's distance price `AWAY` from 0.000227 to 0.000045 and raise
`LEAN` from 0.75 to 0.85 in `strategy/joint-step.js`, so the final step moves
more fully toward the book the three drift readings agree on instead of stopping
short of it.

Rebuilt on head 7f07327. In-sample backtest over the 32 published samples
against that head: Sharpe delta +0.333 (SE 0.091), mean move 0.0854 of the 0.10
limit, double-cost delta +0.023, turnover 1.034x head, mean gross 0.724,
invested 100% of hours, peek ic_hour 0.010. Both halves of the samples are
positive (+0.33 / +0.32), as are all four quarters.
