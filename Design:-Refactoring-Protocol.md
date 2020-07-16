Dechiffrering the interaction between an editor and the edit server in
`c-xrefactory` isn't easy. The protocol isn't very clear or
concise. Here I'm starting to collect the important bits of the
invocation, the required and relevant options and the returned
information.

The test cases for various refactoring operations should give you some
more details.

All of these require a `-p` (project) option to know which c-xref
project options to read.

## General Principles

Any refactoring must be done using a separate invocation, the edit
server mode cannot handle refactorings. (Why this design choice?)

If the refactoring succeeds the suggested edits is a per usual in the
communications buffer.

However, there are a couple of cases where the communcation does not
end there. (My guess at this point is that it is the refactoring
server that closes the connection when it is done...)

## Rename

*Invocation:* `-rfct-rename -renameto=NEW_NAME -olcursor=POSITION FILE`

*Semantics:* The symbol under the cursor (at POSITION in FILE) should
be renamed (replaced at all occurrences) by NEW_NAME.

*Result:* sequence of
```
<goto>
 <position-off off=POSITION len=N>FILE</position-off>
</goto>
<precheck len=N>STRING</precheck>
```
followed by sequence of
```
<goto>
 <position-off off=POSITION len=N>FILE</position-off>
</goto>
<replacement>
 <str len=N>ORIGINAL</str>  <str len=N>REPLACEMENT</str>
</replacement>
```

