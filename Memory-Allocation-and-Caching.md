There are multiple levels of memory management.

- Why is this required (possibly because of the long running server
model)?
- Exactly how is this memory is allocated?
- Why handle this allocation in disparate spaces?
- Why does not standard malloc()/free() suffice?

There is obviously some caching going on. Don't know of what at this
point. Tag data?

# Memory "types"

There seems to be a number of semi-static areas in which various kinds of data can be allocated:
````
extern S_memory *cxMemory;
extern char tmpMemory[SIZE_TMP_MEM];
extern char memory[SIZE_workMemory];
extern char tmpWorkMemory[SIZE_tmpWorkMemory];
extern int tmpWorkMemoryi;
extern char ppmMemory[SIZE_ppmMemory];
extern int ppmMemoryi;
extern char ftMemory[SIZE_ftMemory];
extern int ftMemoryi;
extern int olcxMemoryAllocatedBytes;
extern jmp_buf s_memoryResize;
extern char mbMemory[SIZE_mbMemory];
extern int mbMemoryi;
````
The details of the use of the various areas has to be investigated.

# Allocation functions

For each type of memory there are allocation functions. E.g

````
/* java class-file read allocations ( same memory as cpp !!!!!!!! ) */
#define CF_ALLOC(p,t)           {SM_ALLOC(ppmMemory,p,t);}
#define CF_ALLOCC(p,n,t)        {SM_ALLOCC(ppmMemory,p,n,t);}
#define CF_REALLOCC(p,n,t,on)	{SM_REALLOCC(ppmMemory,p,n,t,on);}
#define CF_FREE_UNTIL(p)        {SM_FREE_UNTIL(ppmMemory,p);}
#define CF_FREE(p)              { }

/* cross - references global symbols allocations */
#define CX_ALLOC(p,t)           {DM_ALLOC(cxMemory,p,t);}
#define CX_ALLOCC(p,n,t)        {DM_ALLOCC(cxMemory,p,n,t);}
#define CX_FREE_UNTIL(p)        {DM_FREE_UNTIL(cxMemory,p);}
````

Note the SM_ and DM_ prefix which seems to indicate difference in allocation. Possibly
"Static Memory" and "Dynamic Memory" since the `XM_ALLOCC()` functions looks different in
this aspect.

Here are all the `*_ALLOCC()` functions:

````
head.h 157:#define PP_ALLOCC(p,n,t)        {SM_ALLOCC(ppmMemory,p,n,t);}
head.h 164:#define CF_ALLOCC(p,n,t)        {SM_ALLOCC(ppmMemory,p,n,t);}
head.h 171:#define CX_ALLOCC(p,n,t)        {DM_ALLOCC(cxMemory,p,n,t);}
head.h 176:#define FT_ALLOCC(p,n,t)        {SM_ALLOCC(ftMemory,p,n,t);}
head.h 181:#define OPT_ALLOCC(p,n,t)       {DM_ALLOCC(((S_memory*)&s_opt.pendingMemory),p,n,t);}
memmac.h 21:#define SM_ALLOCC(mem,p,n,t) {\
memmac.h 32:#define SM_ALLOC(mem,p,t) {SM_ALLOCC(mem,p,1,t);}
memmac.h 55:#define DM_ALLOCC(mem,p,n,type) {\
memmac.h 65:#define DM_ALLOC(mem,p,t) {DM_ALLOCC(mem,p,1,t);}
````

This also seems to indicate that each type of memory is either dynamic or static and handled either as an
array of pointers to dynamically allocated memory or a static array of "bytes" with an index.

# Duality of XX_ALLOC() and StackMemAlloc()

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
The only difference is that the latter returns the pointer and the former writes the address in
the first argument to the macro.

This obviously has to be sorted out and standardized to the latter form.