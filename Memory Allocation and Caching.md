There are multiple levels of memory management.

- Why is this required (possibly because of the long running server
model)?
- Exactly how this memory is allocated?
- Why handle this allocation in disparate spaces?
- Why does not standard malloc()/free() suffice?

There is obviously some caching going on. Don't know of what at this
point. Tag data?
