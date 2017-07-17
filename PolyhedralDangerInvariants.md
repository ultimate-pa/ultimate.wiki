# Polyhedral Danger Invariants

## High level comparison of danger invariants and safety invariants implementation

* Input is ICFG (interprocedural control flow graph)

* We map templates to locations of program

* Calls and Returns are not yet supported. We use our Boogie procedure inlining to handle programs with several procedures (hence, we cannot handle recursive programs).