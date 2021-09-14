The _c-xref_ program is actually a mish-mash of a multitude of
features baked into one program. This is a major cause of the mess
that it is source-wise.

It was

- a generator for persistent cross-reference data
- a reference server for editors, serving cross-reference, navigational and completion data for over a protocol
- a refactoring server (the worlds first to cross the Refactoring Rubicon)
- an HTML cross-reference generator (probably the root of the project)
- a C macro generator for structure fill (and other) functions

Is the first three that are unique and constitutes the great value of
this project. The last two have been removed from the source.
