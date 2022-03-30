_**The `-user` option has now been removed, both in the tool and the editor adaptors, and with it one instance of a hashlist, the `olcxTab`**_

There is an option called `-user` which Emacs sets to the frame-id. To me that indicates that the concept is that for each frame you create you get a different "user" with the `c-xref` server that you (Emacs) created.

The jedit adapter seems to do something similar:

    options.add("-user");
    Options.add(s.getViewParameter(data.viewId));

Looking at the sources to find when the function `olcxSetCurrentUser()` is called it seems that you could have different completion, refactorings, etc. going on at the same time in different frames.

Completions etc. requires user interaction so they are not controlled by the editor in itself only. At first glance though, the editor (Emacs) seems to block multiple refactorings and tag maintenance tasks running at the same time.

This leaves just a few use cases for multiple "users", and I think it adds unnecessary complexity. Going for a more "one user" approach, like the model in the language server protocol, this could really be removed.
