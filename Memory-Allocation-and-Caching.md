There are multiple levels of memory management.

- Why is this required (possibly because of the long running server
model)?
- Exactly how is this memory is allocated?
- Why handle this allocation in disparate spaces?
- Why does not standard malloc()/free() suffice?

There is obviously some caching going on. Don't know of what at this
point. Tag data?

# Allocation

There seems to be a number of semi-static areas in which various kinds of data can be allocated:
````
char tmpMemory[SIZE_TMP_MEM];
char memory[SIZE_workMemory];
char ppmMemory[SIZE_ppmMemory];
char mbMemory[SIZE_mbMemory];
char ftMemory[SIZE_ftMemory];
int ftMemoryi = 0;
char tmpWorkMemory[SIZE_tmpWorkMemory];
int tmpWorkMemoryi = 0;
````
The details of the use of the various areas has to be investigated.

## Duality of allocation functions

There are two very similar sets of allocation functions for "stack memory", the macros `XX_ALLOC`
and `XX_ALLOCC` which writes an address to the allocated memory into the first argument, and `stackMemory*`
which (in the normal C convention) returns a pointer:

````
/* stack memory synchronized with program block structure */
#define XX_ALLOC(p,t)           {p = (t*) stackMemoryAlloc(sizeof(t)); }
#define XX_ALLOCC(p,n,t)        {p = (t*) stackMemoryAlloc((n)*sizeof(t)); }
#define XX_FREE(p)              { }

#define StackMemPush(x,t) ((t*) stackMemoryPush(x,sizeof(t)))
#define StackMemAlloc(t) ((t*) stackMemoryAlloc(sizeof(t)))
````

This obviously has to be sorted out and standardized to the latter form.