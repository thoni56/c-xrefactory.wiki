Here are some speculations about how the complex file reading is structured.

First the code is *terrible*, lost of single and double character
variables (`cc`, `ccc`, ..) and lost of administration on local
variables rather than the structures that are actually there. And
there are also a lot of macros. Unfortunately macros is hard to
refactor to functions.

TODO: Find a way to generally refactor a macro to a function.

Then each file (identified by a filenumber) seems to have a
`lexBuffer` tied to it so that you can just continue from where ever
you were. That in turn contains a `CharacterBuffer` (renamed from
`charBuf`) that handles the actual character reading. The intricate
interaction between these are yet to be discovered.
