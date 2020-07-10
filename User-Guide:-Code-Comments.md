`c-xref` supports special _code comments_. They allow commenting out code but the code will still be
analyzed by `c-xref`. This means that renames and references work within these comments too.

The format is a normal comment but where the first character is the `&`, and, in case of block comments,
they should also end with `&`. E.g

    /*& if (a... &*/

or

    //& sb->next = 0;

NOTE that they will be parsed as normal code, so syntax errors might trip up the analysis and you can't mix
text and code. This will give a syntax error for example:

    //& This was: if (a...

Syntax errors are not a big problem, since `c-xref` usually recovers fairly quickly, but they will give an extra line
in the update log, and might cause some symbols not to be recognized.

