# Concurrent Boogie and Pthreads

## Introductory Material

### Boogie
[Spezifikation von Boogie (noch kein Support für Nebenläufigkeit)](http://research.microsoft.com/en-us/um/people/leino/papers/krml178.pdf)

[Other tool for verifying Boogie](http://rise4fun.com/Boogie)

[Boogie interpreter](http://rise4fun.com/Boogaloo)

[Some extension of Boogie for concurrency](http://research.microsoft.com/apps/pubs/?id=238907) (maybe not what we want)

### Ultimate
[Web interface of Ultimate Automizer](https://ultimate.informatik.uni-freiburg.de/automizer/)

[Installation instructions](https://github.com/ultimate-pa/ultimate/wiki/Installation)

[Our workaround for verification of concurrent programs](https://ultimate.informatik.uni-freiburg.de/?ui=int&tool=concurrent_trace_abstraction)

[Our Boogie extensions](https://github.com/ultimate-pa/ultimate/wiki/Boogie)

### Pthreads
[Pthreads in Wikipedia](https://en.wikipedia.org/wiki/POSIX_Threads)

Example programs that we would like to handle are in the pthreads* subfolders of the [SV-COMP C benchmarks](https://github.com/sosy-lab/sv-benchmarks/tree/master/c)


## Project Goals
- Erweitere Boogie in Ultimate um Support für Nebenläufigkeit.
    + Herausfinden ob existierende Boogie Erweiterungen geeignet sind.
    (z.B. CIVIL siehe oben)
    + Erweitere unseren Boogie AST um neue Sprachkonstrukte.
    + Erweitere unseren Boogie Parser.
- Erweitere unsere C-> Boogie Übersetzung um Support für pthread.