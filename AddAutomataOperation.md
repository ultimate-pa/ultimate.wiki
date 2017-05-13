# How-to add a new automata operation

## Automata in Ultimate
The automata support in Ultimate is split into two "modules".
* The actual automata library which contains the implementations of automata and their operations.
If you want to integrate our automata library in your tool, this module is sufficient.
* The Automata Script Interpreter which is a text-based user interface for the automata library.
Automata Script is a file format that allows you to write down automata and to write down automata operations that should be executed by Ultimate. You can find several examples of these files on the [Automata Library website](https://ultimate.informatik.uni-freiburg.de/automata_library)

## Add a new Operation
Implement an [IOperation](../../blob/dev/trunk/source/Library-Automata/src/de/uni_freiburg/informatik/ultimate/automata/IOperation.java) according to the conventions written in the class documentation.
If your class file is stored in one of the following packages or subfolders, it will be immediately available to the Automata Script Interpreter.
* "de.uni_freiburg.informatik.ultimate.automata.alternating",
* "de.uni_freiburg.informatik.ultimate.automata.nestedword.buchi",
* "de.uni_freiburg.informatik.ultimate.automata.nestedword.operations",
* "de.uni_freiburg.informatik.ultimate.automata.petrinet",
* "de.uni_freiburg.informatik.ultimate.automata.tree.operations"

Automata operations in Automata Script are not case sensitive.

## Limitations
The types supported by the Automata Script Interpreter are
* bool
* int
* all types of automata supported by ultimate
* various kinds of words (word, lasso-shaped omega words, nested words, lasso-shaped omega nested words, trees)
Hence, if your operation takes as input or returns a different type (e.g., HashSet of automata) you will not be able to use the operation in the Automata Script Interpreter.