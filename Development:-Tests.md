# Tests

## Unittests

There are very few unittests at this point. All use `Cgreen` as the
unittest framework. If you are unfamiliar with it the most important
point is that it can mock functions, so you will find mock
implementations of all external functions for a module in a
corresponding `<module>.mock` file.

Most modules are at least under test, meaning there is a
<module>_tests.c in the unittest directory.

Since the dependencies of almost all modules are complex it is hard to
create good unittests.

## Acceptance tests

In the `tests` directory you will find tests that exercise the external
behaviour of `c-xref`. Some tests actually do only that, they wouldn't
really count as tests.
