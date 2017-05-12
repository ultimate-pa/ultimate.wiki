# More types of statements
* Should we handle assume statements separately?
* Call/return statements?

# Comparison to related work
* test

# Several error traces
Should we consider several error traces?

How?

# Proof of correctness
Add a lemma that says:
If Hoare triple `{P} pi[i] {Q}` is unsatisfiable and `pi[i]` is in the unsatisfiable core, then
 * if `pi[i]` is an assignment statement `x := t`, then `P => WP(Q, havoc(x))` does not hold.
 * if `pi[i]` is a havoc statement `havoc(x)`, then `P => WP(Q, havoc(x))` does not hold.

# Skeleton for the paper