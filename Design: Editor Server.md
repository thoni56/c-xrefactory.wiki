When serving an editor the c-xrefactory application is divided into
the server, _c-xref_ and the editor part, at this point only emacs:en
are supported so that's implemented in the env/emacs-packages. (The
jEdit source is now also resurrected, but it is completely untested.)

# Interaction

The initial invocation of the edit server creates a process with which
communication is over stdin/stdout using a protocol which from the editor
is basically a version of the command line options.

When the editor has delivered all information to the server it sends 'end-of-option'
as a command and the edit server processes whatever it has and responds with '\<sync\>'
which means that the editor can fetch the result in the file it named as the output file
using the '-o' option.

NOTE: As long as the communication between the editor and the server is open, the same
output file will be used. This makes it hard to catch some interactions, since an editor
operation might result in multiple interactions, and the output file is then re-used.

Setting the emacs variable `c-xref-debug-mode` forces the editor to copy the content of
such an output file to a separate temporary file before re-using it.

For some interactions the editor starts a completely new and fresh `c-xref` process...

## Protocol

Communication between the editor and the server is performed using
text through standard input/output to/from _c-xref_. The protocol is
defined in src/protocol.tc and must match env/emacs/c-xrefprotocol.el.

The definition of the protocol only caters for the server->editor part,
the editor->server part consists of command lines resembling the command
line options and arguments, and actually is handled by the same code.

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

## Invocation of server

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

DONE: test/read_xrefs is a simple interaction with the server. (Which doesn't really work at this point.)

## Communication Protocol

The editor server is started using the appropriate command line option
and then it keeps the communication over stdin/stdout open.

The editor part sends command line options to the server, which looks
something like (from the read_xrefs test case):

    -encoding=european -olcxpush -urldirect  "-preload" "<file>" "-olmark=0" "-olcursor=6" "<file>" -xrefrc ".c-xrefrc" -p "<project>" -user 1
    end-of-options

In this case the "-olcxpush" is the operative command which results in
the following output

    <goto>
     <position-lc line=1 col=4 len=66>CURDIR/single_int1.c</position-lc>
    </goto>

As we can see from this interaction, the server will handle (all?)
input as a command line and manage the options as if it was a command
line invocation.

This explains the intricate interactions between the main program and
the option handling.

The reason behind this might be that a user of the editor might be
editing files on multiple projects at once, so every
interrogation/operation needs to clearly set the context of that
operation, which is what a user would do with the command line
options.

## Debugging the protocol

There is a "pipe spy" in `tests/sandboxed_emacs`. You can build the spy using

    make spy

and then start a sandboxed Emacs which invokes the spy using

    make

This Emacs will be sandboxed to use its own .emacs-files and have HOME set to this
directory.

The spy will log the communication between Emacs and the *real* `c-xref` (`src/c-xref`)
in log files in `/tmp`.

NOTE that Emacs will invoke several instanced of what it believes is the real `c-xref` so
there will be several log files to inspect.

## OLCX Naming

It seems that all on-line editing server functions have an `olcx` prefix,
"On-Line C-Xrefactory", maybe...
