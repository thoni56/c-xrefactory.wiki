The source code for `c-xrefactory` was using a very old C style with a separate `proto.h` where all
prototypes for all externally visible functions were placed. Definitions are all over the place and
it was hard to see where data is actually declared. This must change into module-oriented
include-strategy.

Of course this will have to change into the modern x.h/x.c externally visible interface model so
that we get clean modules that can be unittested.

The function prototypes have been now moved out to header files for each "module". Some of the types have
also done that, but this is still a work in progress.
