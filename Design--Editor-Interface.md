# Overview

I've been focusing on the Emacs interface since `Jedit` is not so popular anymore and I'm an Emacs-guy.

Basically Emacs (and probably other editors) starts `c-xref` in "server-mode" using `-task_regime_server` which connects the editor with `c-xref` through stdout/stdin.

Commands are sent on the standard input which looks very much like command line options, and in fact `c-xref` will parse that input in the same way using the same code. When the editor sends an `end-of-options` line, the server will start executing whatever was sent, and return some information in a separate file, usually in `/tmp` and always given as an `-o` option when starting `c-xref`.

When the server has finished the command and placed the output in the output file it sends a `<sync>` reply.

The editor can then pick the result from the output file and do what it need to do.

# Invocations

The editor invokes a new `c-xref` process for the following cases:

## Refactoring

Each refactoring operation calls a new instance of `c-xref`.

## Create project

When a `c-xref` function is executed in the editor and there is no project covering that file, an interactive "create project" session is started, which is run be a separate `c-xref` process.

# Buffers

There is some magical buffer management happening inside of `c-xref` which is not clear to me at this point. Basically it looks like the editor-side tries to keep the server in sync with which buffers are opened with what file...

At this point I suspect that `-preload <file1> <file2>` means that the editor has saved a copy `<file1>` in `<file2>` and requests the server to set up a "buffer" describing that file.

This is essential when doing refactoring since the version of the file most likely only exists in the editor, so the editor has to tell the server the current content somehow, this is the `-preload` option.