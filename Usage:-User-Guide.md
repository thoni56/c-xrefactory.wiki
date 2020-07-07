# Introduction

This is a very initial version of a better User Guide for
`c-xrefactory`. There is a lot of documentation in the Emacs files and
the help and info texts there. So this will be a more readable and
complete documentation on what you can do with `c-xrefactory` and how
you can configure it to your specific context.

Currently the most extensive documentation is the doc folder (the `.man`
and `.txt` files) and the Emacs info accessible from the Emacs menu
`C-xref -> C-xref Misc -> C-xref Help`.

# Emacs configuration

There are some interesting and valuable customizations available for using
`c-xref` from Emacs accessible from the menu `C-xref -> Options`. Some of those
are almost invaluable. (I use a dark theme and then the standard colouring for
the completion buffer is almost unusable.)

I also recommend

    (add-hook 'c-mode-common-hook 'c-xref-add-key-bindings-to-current-local-keymap)

as this will add two convenient keys to the local keymap:

    M-.    - Browse symbol under cursor
    M-TAB  - Complete, as a more convenient alternative to F8 (at least for me with a 65% keyboard ;-)

# Compiler defines

In order to analyze the source code in the same way as you compiler
does, there are two ways it uses to do this.

## Compiler built-in defines

`c-xrefactory` automatically discovers the defines done by the
compiler by running the compiler and create the same defines before it
analyzes the source. Currently it uses `gcc -E -dM` to do this. If you
are using another compiler you have to use the second method.

## Project file settings

In the project configuration settings in your `.c-xrefrc` file you can
place definitions that are specific for your needs. There you can also
define different settings for multiple runs, e.g. if your source is
used on Windows you probably have some lines that are not compiled in
a Linux environment, but you still want to be able to include symbols
on those lines in a rename operation whichever platform you do the
refactoring on.

## -pass

In the project settings (in .c-xrefrc) you can specify a number of
passes with different compiler settings in case your project are built
with different defines, on different platforms for example.

This allows `c-xref` to analyse all "branches" and find all
occurrences of variables and function calls even though they might not
be used on the current platform.

# Problems

## c-xref mixes up symbols with the same name in different scopes

This is caused by the tags creation optimizes for speed rather than
correctness. The switch `-exactpositionresolve` turns on the more
careful analysis. To turn this on put the option in the project
definitions. Tags have to be re-generated and this turns off the
possibility for fast updates.