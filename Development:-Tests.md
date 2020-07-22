# Tests

## Unittests

There are very few unittests at this point, only covering single digit
percent of the code. The "units" in this project are unclear and
entangled so creating unittests is hard since it was not build to be
tested, test driven or even clearly modularized.

All unittests use `Cgreen` as the unittest framework. If you are
unfamiliar with it the most important point is that it can mock
functions, so you will find mock implementations of all external
functions for a module in a corresponding `<module>.mock` file.

Many modules are at least under test, meaning there is a
<module>_tests.c in the unittest directory. Often only containing an
empty test.

## Acceptance Tests

In the `tests` directory you will find tests that exercise the external
behaviour of `c-xref`. Some tests actually do only that, they wouldn't
really count as tests.

Most acceptance tests are hacks at this point, Make-scripts tweaked
until it produces some expected output. But at least they get the
coverage up (working our way up to the mid 60%), and more are added as
bugs are found so they provide increasing confidence when developing.

There are two basic strategies for the tests:

- run a `c-xref` command, catch its output and verify
- run a series of command using the EDIT_SERVER_DRIVER, collect output and results and verify

Some tests do not even test its output and only provide coverage.

Some tests do a very bad job at verifying either because my
understanding at that time was very low, or because it is hard to
verify the output. E.g. the "test" for generate references are only
grepping the CXrefs files for some strings, not verifying that they
actually point to the correct place.

Hopefully this will change as the code gets into a better state and
the understanding grows.

### General Setup

Since all(?) `c-xref` operation rely on an options file which must
contain absolute file paths (because the server runs as a separate
process) it must be generated whenever the tests are to be run in a
different location (new clone, test was renamed, ...).

This is performed by using a common template in `tests` and a target
in `tests/Makefile.boilerplate`.

Each test should have a `clean` target that removes any temporary and
generated files, including the `.c-xrefrc` file and generated
references. This way it is easy to ensure that all tests have updated
`.c-xrefrc` files.

### Edit Server Driver Tests

Since many operations are performed from the editor, and the editor
starts an "edit server" process, many tests need to emulate this
behaviour.

The edit server session is mostly used for navigation. Refactorings
are actually performed as separate invocations of `c-xref`.

In `utils` there is a `server_driver.py` script, which will take as
input a file containing a sequence of commands. You can use this to
start an edit, refactory or tag server session and then feed it with
commands in the same fashion as an editor would do. The script also
handles the communication through the buffer file (see [Editor
Interface](./Design:-Editor-Interface)).

### Creating More Edit Server Tests

You can fairly easy re-create a sequence of interactions by using the
sandboxed Emacs in `tests/sandboxed_emacs`.

There are two ways to use it, "make spy" or "make pure". With the
"spy" an intermediate spy is injected between the editor and the edit
server, capturing the interaction to a file.

With "pure" you just get the editor setup with `c-xref-debug-mode` and
`c-xref-debug-preserve-tmp-files` on. This means that you can do what
ever editor interactions you want and see the communication in the
\*Messages\* buffer. See [Editor Interface](./Design:-Editor-Interface)
for details.

Once you have figure out which part of the \*Messages\* buffer are
interesting you can copy that out to a file and run
`utils/messages2commands.py` on it to get a file formatted for input
to `server_driver.py`.

NOTE: the `messages2commands` script removes any `-preload` so you
need to take care that the positions inside the buffers are not
changed between interactions lest the `-olcursor` and `-olmark` will
be wrong. (You can just undo the change after a refactoring or
rename). Of course this also applies if you want to mimic a sequence
of refactorings, like the `jexercise` move method example. Sources will
then change so the next refactoring works from content of buffers, so you
have to handle this specifically.

NOTE: `-preload` is the mechanism where the editor can send modified
buffers to `c-xref` so thay you don't have to save between
refactorings, which is particularly important in the case of extract
since the extraction creates a default name which the editor then does
a rename of.
