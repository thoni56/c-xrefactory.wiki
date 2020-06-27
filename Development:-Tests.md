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

## Acceptance tests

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

### General setup

Since all(?) `c-xref` operation rely on an options file which must
contain absolute file paths (because the server runs as a separate
process) it must be generated whenever the tests are to be run in a
different location (new clone, test was renamed ...).

This is performed by using a common template in `tests` and a target
in `tests/Makefile.boilerplate`.

Each test should have a `clean` target that removes any temporary and
generated files, including the `.c-xrefrc` file and generated
references. This way it is easy to ensure that all tests have updated
`.c-xrefrc` files.

### Edit server driver tests

Since many operations are performed from the editor, and the editor
starts an "edit server" process, many tests need to emulate this
behaviour.

In `utils` there is a `edit_server_driver.py` script, which will take
as input a file containing a sequence of commands. Using this allows a
test to start an edit server session and then feed it with commands in
the same fashion as an editor would do.

NOTE: it seems as the edit server session is mostly used for
navigation. Refactorings are actually performed as separate
invocations to `c-xref`.
