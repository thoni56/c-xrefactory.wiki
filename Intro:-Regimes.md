As the base for `c-xrefactory` is some kind of cross-referencing
engine, there are traces of multiple responsibilities, all still
functional. The command line options `-regime X`/`s_opt.taskRegime` as
shown in the final lines in `main()`.

They are intertwined, probably through re-use of already existing
functionality when extending to a refactoring browser.

TODO?: Strip away the various "regimes" into more separated concerns.
