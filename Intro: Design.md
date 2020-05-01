The _c-xref_ program is actually a mish-mash of a multitude of
features baked into one program. This is a major cause of the mess
that it is source-wise.

It is

- an HTML cross-reference generator (probably the root of the project)
- a generator for persistent cross-reference data
- a reference server for editors, serving cross-reference, navigational and completion data for over a protocol
- a refactoring server (the worlds first to cross the Refactoring Rubicon)
- a generator for structure-fill macros, enumeration value name strings

The last one is an add-on which should be removed. The first is a kind of a Doxygen-precursor, which might be useful.
But it is the middle three that are unique and constitutes the great value of this project.
