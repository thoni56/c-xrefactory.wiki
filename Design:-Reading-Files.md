Here are some speculations about how the complex file reading is structured.

Each file is identified by a filenumber, which is an index into the
file table, and seems to have a `lexBuffer` tied to it so that you can
just continue from where ever you were. That in turn contains a
`CharacterBuffer` (renamed from `charBuf`) that handles the actual
character reading.

And there is also an "editorBuffer"...

The intricate interaction between these are yet to
be discovered.

As of this minute it looks like lexing/scanning is performed in two
layers, one in `lex.c` which seems to be doing the actual lexing into
lexems, and another level in `yylex.c` which uses some type of lexem
encoding (as can be seen in `lexmac.h` which has a HUGE and a non-HUGE
encoding schema).
