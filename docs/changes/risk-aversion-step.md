# Raise risk aversion across the final steps

Raise aversion in the joint step (AVERSION 190->218.5, RISK 148->170.2) and
the tide step (AVERSION 110->180), lean less far from the reference book
(LEAN 0.75->0.56, AWAY 0.000227->0.000125), and rebalance the reconciliation
(TRACKING 102->51, IMPACT 95->60, RATE 0.00157->0.0011304, arithmetic
forecast weight 0.33->0.5). Currents read faster (RANGE 0.4->0.2,
LONG 168->84, TEMPER 0.5->1) and execution prices fees higher
(FEE_MULT 1.25->2.5).

Rebuilt on head 7f07327. In-sample backtest over the 32 published samples
against that head: Sharpe delta +0.829 (SE 0.107), mean move 0.0898 of the
0.10 limit, double-cost delta +0.321, turnover 1.008x head, mean gross
0.701, peek ic_hour 0.006. Both halves positive (+0.98 / +0.66), all four
quarters positive (+0.81 / +1.09 / +0.81 / +0.49).
