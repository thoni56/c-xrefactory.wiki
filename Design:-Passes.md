There is a variable in `main()` called `firstPassing` which is set and passed
down through `mainEditServer()` until it is reset in
`mainFileProcessingInitialisations()` after `initCaching()`.

This seems to be a very hacky way to only initialize caching
once... Maybe I'm missing something...

It might be connected to the fact that `c-xref` allows for passing
over the analyzed source multiple passes in case you compile the
project sources with different C defines. Variables in the `c-xref`
sources indicate this, e.g the loops in `mainEditServerProcessFile()`
and `mainXrefProcessInputFile()` (which are both strangely limited by
setting the maxPass variable to 1 before entering the loop...).
