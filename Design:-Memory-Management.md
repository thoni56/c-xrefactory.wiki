There are multiple levels of memory management.

- Why is this required (possibly because of the long running server
model)?
- Exactly how is this memory allocated?
- Why handle this allocation in disparate spaces?
- Why does not standard malloc()/free() suffice?

There is obviously some caching going on. Don't know of what at this
point. Tag data?

# Memory "types"

Mostly `c-xrefactory` does its own memory management. It uses a number
of different strategies, which has/had its own macros.

# Static memory allocation

Static memory (SM_ prefix) are static areas allocated by the compiler
which is then indexed using a similarly named index variable
(e.g. `ftMemory` and `ftMemoryIndex`), something the macros took
advantage of. These are

- `ftMemory`
- `ppmMemory`
- `mbMemory`

Two special cases of static memory also exist:

- `stackMemory` - synchronous with program structure and has CodeBlock markers
- `tmpMemory` - seems not to be an actual memory, but instead just a temporary area where filenames and other strings can be stored temporarily

These areas cannot be extended, when it overruns the program stops.

# Dynamic memory allocation

## Using the Memory structure

This structure is used for one of the two dynamic memory allocation
schemes, one where overflow handling can be triggered. The structure
contains a function pointer that can be invoked when overflow occurs.

The scary part of this is that it assumes that directly after it,
there is a area of some arbitrary size that can be used for
allocation. `dm_alloc()`, previously a macro, returns pointers into
that area.

(Not all compilers and/or architectures are happy with this, so it is
a priority to do away with this.)

There are two instances of this type of memory:

- `cxMemory` - the crossreference data, which can actually expand using
  the `cxMemoryOverflowHandler()`
  
- `optMemory` - which is part of the options structure that is saved,
  copied and what not, cannot expand as the overflow handler calls
  `fatalError()`.
  
  
`cxMemoryOverflowHandler()` just throws all cxMemory away and
allocates a new area containing a fresh Memory structure as the head
and an empty area to allocate from.

It is strange that `optMemory` is using the Memory structure, it could
easily have been managed as a static area...

## Using malloc()

There is a second type of dynamic memory, of which there is only one,
the `olcxMemory`. In fact, this is not actually an area, more like a
normal dynamic allocation. Each area is just `malloc()`ed, but the
size of tallied and when the maximum is reached an attempt to free
older, "known", olcx-allocated areas is made.


