When serving an editor the c-xrefactory application is divided into
the server, _c-xref_ and the editor part, at this point only emacs:en
are supported so that's implemented in the env/emacs-packages. (The
jEdit source is now also resurrected, but it is completely untested.)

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
