# Components
 * Horn clause file format to Horn Clause Graph
    * Convert Horn clauses (in some text format) to a graph stucture (let's call it HornClauseGraph, HCG)
 * Horn clause graph to Program Tree Automaton
    * Convert the Horn Clause Graph to a Tree Automaton, analogous to the "Program Automaton" in Automizer
 * Adapt CegarLoop from Automizer
    * Currently it works on Nested Word Automata, we want a version that works on Tree Automata
 * Ground derivation to Interpolant Tree Automaton
    * Construct a Tree Automaton from a Horn clause ground derivation, analogous to the "Interpolant Automaton" or "Data Automaton"
 * Adapt TraceChecker for trees
    * have a Tree<IHornAction> Object or so
    * Build something like SSA from it
 * Basic data structures
    * Graph node for Horn Clause Graph
    * Edge for Horn Clause Graph
    * 