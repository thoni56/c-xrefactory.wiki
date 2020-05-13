_C-xref_ uses a patched version of berkley yacc to generate
parsers. There are a number of parsers

- C
- Yacc
- Java
- C expressions

There are also traces of calls to the C++ parser that existed
but was proprietary.

The patch to byacc is mainly to the skeleton and seems to relate
mostly to handling of errors and adding a recursive parsing feature
that is required for Java. It is not impossible that the change can be
adapted to other versions of yacc, but this has not be tried.

Some changes are also made to be able to accomodate multiple parsers
in the same executable. The Makefile generates the parsers and renames
them as appropriate.

TODO?: Should we just scrap the Java support and focus on C since a)
the Java support is for ancient Java versions and b) there are more mature Java
refactoring support available?
