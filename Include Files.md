This code is using very old C style with a separate proto.h where all
prototypes for all externally visible functions were placed.

Definitions are all over the place and it is hard to see where data is
actually declared. This must change into module-oriented
include-strategy.

This file also is used in the "generation" step, which I can't
understand right now. Does the "generation" step create internal data
for c-xref source code!?!??! I think this is because of the
bootstrapping of fill macros etc.

Of course this will have to change into the modern x.h/x.c externally
visible interface model so that we get clean modules that can be
unittested.
