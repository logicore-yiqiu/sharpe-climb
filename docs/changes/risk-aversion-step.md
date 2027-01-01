# Raise risk aversion in the final steps

Raise `AVERSION` 190->256.5 and `RISK` 148->199.8 in `strategy/joint-step.js`
(with `AWAY` 0.000227->0.000085, `LEAN` 0.75->0.8), halve `TRACKING`
102->51 in `strategy/reconcile.js`, and halve `RANGE` 0.4->0.2 and `LONG`
168->84 in `strategy/currents.js`. The head book carries more variance than
the drift readings justify; pricing that variance higher in the last steps
shrinks the book toward the readings' agreement instead of stopping short.

Rebuilt on head 7f07327. In-sample backtest over the 32 published samples
against that head: Sharpe delta +0.675 (SE 0.129), mean move 0.0892 of the
0.10 limit, double-cost delta +0.358, turnover 0.957x head, mean gross
0.681, invested 100% of hours, peek ic_hour -0.008. Both halves of the
samples are positive (+0.77 / +0.53), as are all four quarters
(+0.46 / +1.02 / +0.57 / +0.49).
