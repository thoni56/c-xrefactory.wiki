The _c-xref_ program is actually a mish-mash of a multitude of
features baked into one program. This is a major cause of the mess
that it is source-wise.

It is

- an HTML cross-reference generator (probably the root of the project)
- a generator for persistent cross-reference data
- a reference server for editors, serving cross-reference, navigational and completion data for over a protocol
- a refactoring server (the worlds first to cross the Refactoring Rubicon)

## Editor-Server

The c-xrefactory application is divided into the server, _c-xref_ and
the editor part, at this point only emacs:en are supported so that's
implemented in the env/emacs-packages. (The jEdit source is now
also resurrected, but it is completely untested.)

### Protocol

Communication between the editor and the server is performed using
text through standard input/output to/from _c-xref_. The protocol is
defined in src/protocol.tc and must match env/emacs/c-xrefprotocol.el.

NOTE: I find it strange that the macros for C define static variables for
these PROTOCOL_ITEMs in every C unit that includes _protocol.h_.

NOTE: that there has been an improvement here since we now only
generate a .c-file for the option data which is access through the
.h-definitions as per normal, modern, C-style.

NOTE: There is a similar structure with _c-xrefprotocol.elt_ which
includes _protocol.tc_ to wrap the PROTOCOL_ITEMs into
`defvar`s. Although, at this point, I don't understand exactly where
that expansion is done for Emacs-lisp.

NOTE: there is now some Makefile trickery that ensures that these two
are in sync.

TODO: Create tests that exercise the protocol, both directions.

### Invocation of server

It is at this point a bit unclear how the server calls actually
work. It seems like the editor fires up a server and keeps talking
over the established channel (elisp function
'c-xref-start-server-process'). This puts extra demands on the memory
management in the server, since it might need to handle multiple
information sets and options (as read from a .cxrefrc-file) for
multiple projects simultaneously over a longer period of
time. (E.g. if the user enters the editor starting with one project
and then continues to work on another then new project options need to
be read, and new tag information be generated, read and cached.)

TODO: Figure out and describe how this works by looking at the
elisp-sources.

FINDINGS:
- c-xref-start-server-process in c-xref.el
- c-xref-send-data-to-running-process in c-xref.el
- c-xref-server-call-refactoring-task in c-xref.el

TODO: create some examples and tests for this context.

## Bootstrapping

### Rationale

_c-xref_ uses a load of structures, and lists of them, that need to be
created and initialized in a lot of places (such as the parsers). To
make this somewhat manageable, _c-xref_ itself parses the strucures
and generates macros that can be used to fill them with one call.

_c-xref_ is also bootstrapped into reading in a lot of predefined
header files to get system definitions as "preloaded
definitions".

NOTE: Why this pre-loading is necessary, I don't exactly know. It
might be an optimization. In any case it creates an extra complexity
building and maintaining and to the structure of _c-xref_.

### Mechanism

The bootstrapping uses _c-xref_'s own capability to parse C-code and
parse those structures and spit out filling macros, and some other
stuff.

This is done using options like `-task_regime_generate' which prints a
lot of data structures on the standard output which is then fed into
generated versions of _strFill_, _strTdef_(no longer exists) and
_enumTxt_ by the Makefile.

The process starts with building a _c-xref.bs_ executable from checked
in sources. This compile uses a BOOTSTRAPPING define that causes some
header files to include pre-generated versions of the generated files
(currently _strFill.bs.h_ and _enumTxt.bs.h_) which should work in all
environments.

NOTE: if you change the name of a field in a structure that is subject
to FILL-generation you will need to manually update the
_strFill.bs.h_, but a "make cleaner all" will show you where those are.

After the _c-xref.bs_ has been built, it is used to generate _strFill_
and _enumTxt_ which might include specific structures for the current
environment.

HOWEVER: if FILL macros are used for structures which are different on
some platforms, say a FILE structure, that FILL macro will have
difference number of arguments, so I'm not sure how smart this "smart"
generation technique actually is.

TODO: Investigate alternative approaches to this generate "regime",
perhaps move to a "class"-oriented structure with initialization
functions for each "class" instead of macros.

### Compiler defines

In _options.h_ there are a number of definitions which somehow are
sent to the compiler/preprocessor or used so that standard settings
are the same as if a program will be compiled using the standard
compiler on the platform. At this point I don't know exactly how this
conversion from C declarations to compile time definitions is done,
maybe just entered as symbols in one of the many symboltables?

Typical examples include "__linux" but also on some platforms things
like "fpos_t=long".

I've implemented a mechanism that uses "gcc -E -mD" to print out and
catch all compiler defines in `compiler_defines.h`. This was necessary
because of such definitions on Darwin which where not in the
"pre-programmed" ones.

TODO?: As this is a more general approach it should possibly
completely replace the "programmed" ones in `options.c`?

### Include paths

Also in _options.h_ some standard-like include paths are added, but
there is a better attempt in _getAndProcessGccOptions()_ which uses
the compiler/preprocessor itself to figure out those paths.

TODO?: This is much better and should really be the only way, I think.

## Regimes

As the base for `c-xrefactory` is some kind of cross-referencing
engine, there are traces of multiple responsibilities, all still
functional. The command line options `-regime X`/`s_opt.taskRegime` as
shown in the final lines in `main()`.

They are intertwined, probably through re-use of already existing
functionality when extending to a refactoring browser.

TODO?: Strip away the various "regimes" into more separated concerns.

## Passes

There is a variable in `main()` called `firstPassing` which is set and passed
down through `mainEditServer()` until it is reset in
`mainFileProcessingInitialisations()` after `initCaching()`.

This seems to be a very hacky way to only initialize caching
once... Maybe I'm missing something...

## Memory allocation

There are multiple levels of memory management.

- Why is this required (possibly because of the long running server
model)?
- Exactly how this memory is allocated?
- Why handle this allocation in disparate spaces?
- Why does not standard malloc()/free() suffice?

## Caching

There is obviously some caching going on. Don't know of what at this
point. Tag data?

## Include files

This code is using very old C style with a separate proto.h where all
prototypes for all externally visible functions are placed.

This file also is used in the "generation" step, which I can't
understand right now. Does the "generation" step create internal data
for c-xref source code!?!??! I think this is because of the
bootstrapping of fill macros etc.

Of course this will have to change into the modern x.h/x.c externally
visible interface model so that we get clean modules that can be
unittested.
