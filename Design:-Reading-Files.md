Here are some speculations about how the complex file reading is structured.

Each file is identified by a filenumber, which is an index into the
file table, and seems to have a `lexBuffer` tied to it so that you can
just continue from where ever you were. That in turn contains a
`CharacterBuffer` (renamed from `charBuf`) that handles the actual
character reading.

And there is also an "editorBuffer"...

The intricate interaction between these are hard to follow as the code
here are littered with short character names which are copies of fields
in the structures, and infested with many macros, probably in an ignorant
attempt at optimizing. ("The root of all evil is premature optimization" and
"Make it work, make it right, make it fast".)

It seems to all start in `initInput()` in yylex.c where the single call to
`fillFileDescriptor()` is made. But you might wonder why this function does
some initial reading, this should be pushed down to the buffers in the file
descriptor.

## Lexing/scanning

As of this minute it looks like lexing/scanning is performed in two
layers, one in `lex.c` which seems to be doing the actual lexing into
lexems, and another level in `yylex.c` which uses some type of lexem
encoding (as can be seen in `lexmac.h` which has a HUGE and a non-HUGE
encoding schema).