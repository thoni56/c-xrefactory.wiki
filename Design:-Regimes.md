As the base for `c-xrefactory` is a cross-referencing
engine, there are traces of multiple responsibilities, all still
functional. The command line options `-regime X`/`s_opt.taskRegime` as
shown in the final lines in `main()`.

NB: The HTML source generation has been removed.

They are intertwined, probably through re-use of already existing
functionality when extending to a refactoring browser.

One evidence for this is that the refactory module calls the "main task" as a "sub-task".
This forces some intricate fiddling with the options data structure, like copying and caching it.
Which I don't fully understand yet.

TODO?: Strip away the various "regimes" into more separated concerns.
