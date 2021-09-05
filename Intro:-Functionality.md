The `c-xref` proper can do the following things:

  - create cross-referencing data
  - ~~HTML-ify sources with cross references in links~~
  - answer an editors requests for navigation information
  - perform refactoring operations
  - ~~generate structure fill macros~~

One might surmise that the first two points was the initial purpose of
what the original `Xrefactory` was based upon. Once that was in place
the other followed, and were basically only bolted on top without much
re-architecting the C sources.

What we'd like to do is partition the project into separate parts,
each having a clear usage.

As it happens, the things that `c-xref` can do is also the <s>five</s> <s>four</s> three
"task regimes" that are declared in the sources:

  - RegimeXref
  - ~~RegimeHtmlGenerate~~
  - RegimeEditServer
  - RegimeRefactory
  - ~~RegimeGenerate~~ (was removed when we finally managed to remove the bootstrap step)
