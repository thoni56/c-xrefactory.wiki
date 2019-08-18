There is a variable in `main()` called `firstPassing` which is set and passed
down through `mainEditServer()` until it is reset in
`mainFileProcessingInitialisations()` after `initCaching()`.

This seems to be a very hacky way to only initialize caching
once... Maybe I'm missing something...
