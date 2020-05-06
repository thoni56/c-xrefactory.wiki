# Welcome to the c-xrefactory wiki!

`c-xrefactory` is a project aiming at restoring the sources of an old,
but very useful, project to a state where they can be enhanced and be
the foundation for a highly capable refactoring browser.

It _is_ currently in working condition, so you can use it. For
information about that, see the
[README.md](https://github.com/thoni56/c-xrefactory/blob/master/README.md).

## Caution

As indicated by the
[README.md](https://github.com/thoni56/c-xrefactory/blob/master/README.md),
this is a long term restoration project. So anything you find in this
wiki might be old, incorrect, guesses or actually true.

## Background

You will find some background about the project in the
[README.md](https://github.com/thoni56/c-xrefactory/blob/master/README.md). But
the primary purpose of this wiki is to collect the knowledge and
understanding about how `c-xrefactory` actually works, plans for
making it better, both in terms of working with the source, its
structure and its features.

## Goal

Ultimately this could become a refactoring browser for C (and possibly
Java) that everybody uses. As suggested by @tajmone in #39, by
switching to a general protocol, we could possibly plug this in to
many editors.

However, to do that we need to refactor out the protocol parts. And to
do that we need a better structure, and to dare to change that, we
need to understand more of the intricacies of this beast, and we need
tests. So the normal legacy code catch 22 applies...

## Developing, there be dragons...

First the code is *terrible*, lost of single and double character
variables (`cc`, `ccc`, ..) and lost of administration on local
variables rather than the structures that are actually there. And
there are also a lot of macros. Unfortunately macros are hard to
refactor to functions.

TODO: Find a way to generally refactor a macro to a function.

But actually it's rather fun to be able to make small changes and
see the structure emerge, hone your refactoring and design skills,
and working on a project that started 20 years ago which still is
valuable, to me, and I hope, to others.