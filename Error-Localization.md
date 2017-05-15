# More types of statements
* Should we handle assume statements separately?
* Call/return statements?

# Comparison to related work
* test

# Several error traces
Should we consider several error traces?

How?

# Proof of correctness
We proved that if an assignment statement `Pi[i]` of the form `x:=t` at position **i** is relevant then `P => WP(Q, havoc(x))` does not hold. Where `Q = not WP(false; pi[i+1, n])` and `P = not WP(false; pi[i,n])`.<br />
But the way our algorithm actually works is, it checks if the hoare triple `{P} pi[i] {Q}` is valid <br />
**TO BE CONTINED**


Add a lemma that says:
If Hoare triple `{P} pi[i] {Q}` is unsatisfiable and `pi[i]` is in the unsatisfiable core, then
 * if `pi[i]` is an assignment statement `x := t`, then `P => WP(Q, havoc(x))` does not hold.
 * if `pi[i]` is a havoc statement `havoc(x)`, then `P => WP(Q, havoc(x))` does not hold.

# Skeleton for the paper


# Terminology
(my email form 2017-02-14)
How should we call the "normal" relevancy and the "Golden Frame" relevancy?

Some preliminary ideas.
* "Assignment Relevancy" and "Havoc Relevancy"
* "Restrictive Relevancy" and "Relaxing Relevancy"
* "Input Relevancy"
* Something that does not have "Relevancy" in its name.
* "Error Enforcing" and "Error Admitting"
* "Error Supporting"
* "Error Fostering"
* Something related to "Security"

# Security Analysis
* When is a bug a security bug?
* One possible answer: When some (or only the last?) function whose result is influenced by user/network has the @ symbol. (Means that specific user input can trigger bug)

One task: Check the ``trunk/examples/programs/toy/faultlocalization/vadim/`` examples that Vadim Mutilin form the Linux Verification Center has sent to us.

# Improve Performance
Find bottlenecks in analysis of large counterexamples.
Matthias: The bottleneck for the LDV examples seems to be the array quantifier elimination during the computation of WP for summaries (resp. the return statements).
* The array quantifier elimination can be improved significantly (note for MH: explicit index-value comparison instead of simplifyDDA postprocessing).
* Compute WP without explicit summaries (note for MH: use symbolic summary for return, compute preliminary WP up to call, instanciate symbolic summary, obtain  final WP via post-processing).