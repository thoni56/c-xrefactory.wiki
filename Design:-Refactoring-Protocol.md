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

Refactorings are done using a separate invocation, the edit server
mode cannot handle refactorings. At least that is how the Emacs client
does it (haven't looked at the Jedit version).

I suspect that it once was a single server that did both the symbol
management and the refactoring as there are remnants of a separate
instance of the option structure named "refactoringOptions". Also the
check for the refactoring mode is done using
`options.refactoringRegime == RegimeRefactory` which seems strange.

Anyway, if the refactoring succeeds the suggested edits is a per usual
in the communications buffer.

However, there are a couple of cases where the communcation does not
end there. Possibly because the client needs to communicate some
information back before the refactoring server can finish the job,
like presenting some menu selection.

My guess at this point is that it is the refactoring
server that closes the connection when it is done...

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

