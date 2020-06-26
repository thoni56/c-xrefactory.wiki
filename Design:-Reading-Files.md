Here are some speculations about how the complex file reading is structured.

Each file is identified by a filenumber, which is an index into the
file table, and seems to have a `lexBuffer` tied to it so that you can
just continue from where ever you were. That in turn contains a
`CharacterBuffer` (renamed from `charBuf`) that handles the actual
character reading.

And there is also an "editorBuffer"...

The intricate interactions between these are hard to follow as the code
here are littered with short character names which are copies of fields
in the structures, and infested with many macros, probably in an ignorant
attempt at optimizing. ("The root of all evil is premature optimization" and
"Make it work, make it right, make it fast".)

It seems to all start in `initInput()` in `yylex.c` where the only
call to `fillFileDescriptor()` is made. But you might wonder why this
function does some initial reading, this should be pushed down to the
buffers in the file descriptor.

## Lexing/scanning

Lexing/scanning is performed in two layers, one in `lexer.c` which
seems to be doing the actual lexing into lexems which are but in a
lexembuffer. The higher level "scanning" is performed, as per ususal,
by `yylex.c`. `lexembuffer` defines some functions to put and get
lexems, chars (identifiers and file names?) as well as integers and
positions.

Previously a HUGE model was also available (by re-compilation) to
reach file numbers, lines and columns above 22 bits. But if you have
more than 4 million lines (or columns!) you should probably do
something radical before attempting cross referencing and refactoring.

At this point the put/get lexem functions take a pointer to a pointer
to chars (which presumably is the lexem stream in the lexembuffer)
which it also advances. It would be much better to call them with a
lexemBuffer but there seems to be a few cases where the destination
(often `dd`) is not a lexem stream inside a lexemBuffer.
