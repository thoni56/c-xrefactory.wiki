_**The FILL macros are now fully replaced by native functions or some other,**_
_**more refactoring-friendly, mechanism. Yeah!**_

***

During bootstrapping a large number of macros named ____FILL_xxxx__ is
created. The intent is that you can fill a complete structure with one
call, somewhat like a constructor, but here it's used more generally
every time a complex struct needs to be initialized.

There are even ___FILLF_xxx__ macros which allows filling fields in
sub-structures at the same time.

This is, in my mind, another catastrophic hack that makes
understanding, and refactoring, `c-xrefactory` such a pain. Not to
mention the extra bootstrap step.

I just discovered the compound literals of C99. And I'll experiment
with replacing some of the FILL macros with compound literals assignments
instead.

    FILL_symbolList(memb, pdd, NULL);

could become (I think):

    memb = (SymbolList){.d = pdd, .next = NULL};


If successful, it would be much better, since we could probably get
rid of the bootstrap, but primarily it would be more explicit about
which fields are actually necessary to set.
