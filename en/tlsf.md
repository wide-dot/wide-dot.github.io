---
layout: default
title:  TLSF memory allocator
description: "TLSF memory allocator in 6809 assembly: an implementation of a fast dynamic memory allocator, tested on the Thomson TO8, for any 6809 computer."
image: /images/articles/tlsf/banner.png
date:   2024-01-15
categories: article
banner: /images/articles/tlsf/banner.webp
credits:
  - bentoc (coding)
  - TLSF Research Group
github: https://github.com/bhrousseau/6809-tlsf
hardware: 
  - All 6809 computers
display-instructions: false
---

This document presents an implementation of a TLSF-type memory allocator for the Motorola 6809 processor. It was developed on the Thomson TO8, but nothing in it is specific to that hardware. The routines presented here run on any Motorola 6809-based computer.

## Introduction

There are several ways to use RAM while a program is running.

**Static memory**   
This is memory reserved directly in the program binary when it is built.   
Example of variables in static memory:
```
Addr Binary           Code                  Comments
---- ---------------- --------------------- -------------------------------------------
6312 00               diskid  fcb   $00     ; Disk id
6313 00               nsect   fcb   $00     ; Sector counter
6314 00               track   fcb   $00     ; Track number
6315 00               sector  fcb   $00     ; Sector number
6316                  loaddir
6316 B76312                   sta   >diskid ; Save desired directory id for later check
```

*Constraint*
- The size of the data is fixed when the executable is built.

**The stack**   
It is used to store temporary variables while the program is running. The 6809 has two stack pointers: U (User) and S (System).
Both stacks are used to save or restore the processor registers; the most common use cases are:
- passing arguments to a subroutine
- storing temporary variables
- saving the register context

The S stack has the particularity of being used by the processor itself to save the PC (Program Counter) register when calling a subroutine, or to save the whole register set when an interrupt is serviced.

Example of using the stack to restore the caller's context (B, DP, X, U) and return to the calling program (PC):
```
Addr Binary           Code                  Comments
---- ---------------- ----------------- -------------------
63E6 4F               clra              ; file is not empty
63E7 35DC             puls  b,dp,x,u,pc ; return to caller
```

*Constraint*
- It is a LIFO (Last In, First Out) data structure. You can of course read and write any of its content through indexed access, but freeing space must always be done in the reverse order of insertion.

**The heap**   
This concept has no standard implementation in the context of a 6809 assembly program. It is an organized memory area that can be managed by a *heap manager*, also called a *dynamic memory allocator*.

In the simplest cases, there is no need for a manager. You just define memory ranges reserved for specific objects or functions, using areas that are large enough and determined when the code is written.

A manager, however, gives the program more flexibility. It allows it to:
- share the available space over time, by allocating / freeing data
- load data whose size is not known in advance, without wasting memory

The recommended memory layout is shown in the diagram below. It lets the stack and the heap share the free memory space.   
<div class="row">
    <img loading="lazy" decoding="async" src="/tlsf/image/stack-heap.png" alt="memory diagram: stack and heap" width="35%"/>
</div>


For programs that need a larger amount of memory, it may make sense to store the heap in a dedicated memory page. The layout would then be as follows:   
<div class="row">
    <img loading="lazy" decoding="async" src="/tlsf/image/stack-heap-2.png" alt="diagram of the stack and heap growing towards each other" width="40%"/>
</div>

*Constraint*
- Calling an allocation or deallocation routine has a significant cost.
- Memory fragmentation builds up over successive allocations / deallocations, and must be kept under control.

## Implementation of TLSF (Two-Level Segregated Fit)

TLSF is an algorithm whose memory allocation and deallocation functions have an O(1) time complexity. Execution time is therefore predictable and does not depend on how fragmented the memory is.

For example, this means there is no loop in the code searching for a free block of optimal size during an allocation (malloc). The mechanisms used make it possible to get that free block through indexing.

The results in terms of memory fragmentation are close to those of a "best-fit" approach.

Please refer to the documents below for a detailed explanation of the various kinds of memory allocators and a presentation of TLSF.

*Publications*
- [A constant-time dynamic storage allocator for real-time systems.](/tlsf/paper/jrts2008.pdf) Miguel Masmano, Ismael Ripoll, et al. Real-Time Systems. Volume 40, Number2 / Nov 2008. Pp 149-179 ISSN: 0922-6443.
- [Implementation of a constant-time dynamic storage allocator.](/tlsf/paper/spe_2008.pdf) Miguel Masmano, Ismael Ripoll, et al. Software: Practice and Experience. Volume 38 Issue 10, Pages 995 - 1026. 2008.

### How it works

The TLSF memory allocation system is made of the following elements:

- **memory pool (heap)**   
    A contiguous memory area (the heap) in which the data allocated by the user is stored. TLSF also stores there the properties of the free and allocated blocks.

- **linked list head pointer matrix**   
    This matrix stores the entry point of each linked list referencing the free blocks of the *memory pool*. Each linked list groups blocks of similar sizes.

- **first level bitmap**   
    The first indexing level is stored as a 16-bit word. Each bit indicates the existence of at least one linked list in the second indexing level. Classification is done by power of 2 of the block size.

- **second level bitmaps**   
    The second indexing level uses one 16-bit word for each first-level index. Each bit indicates the existence, in the *linked list head matrix*, of a linked list containing free memory blocks. Classification is linear on the block size, within a range defined by the first indexing level.

For this implementation, the following characteristics were chosen:

- memory pool: allowed size between 8 and 32768 bytes, including a minimum overhead of 4 bytes
- linked list head pointer matrix: 189 16-bit pointers
- first level bitmap: 16 bits
- second level bitmap: 13x16 bits

Here is an overall view of the data used in our implementation. Don't look for a particular sequence of operations or use case in it: the goal is to show the relationships between the various indexing structures.

This example shows one already allocated block and two free blocks, each of a similar size (between 7936 and 8191 bytes inclusive), which is why they are referenced in the same linked list.

<div class="row">
    <img loading="lazy" decoding="async" src="/tlsf/image/index-full.webp" alt="diagram of the full TLSF index" width="100%"/>
</div>


#### Data storage in the *memory pool*

A free block is created in the *memory pool* by writing the following header data at the block's address:

- [ 1 bit ] block type (1: free)
- [15 bits] size-1 (3-x7FFF)   
- [16 bits] previous physical block (address)
- [16 bits] previous free block in the linked list (address)
- [16 bits] next free block in the linked list (address)

For an allocated block, the header is:

- [ 1 bit ] block type (0: allocated)
- [15 bits] size-1 (3-x7FFF)   
- [16 bits] previous physical block (address)

A free block has a minimum size of 4 bytes, which allows an allocated block (4-byte header) to be turned into a free block (8-byte header).

The free or allocated space is located right after the block header.

<div class="row">
    <img loading="lazy" decoding="async" src="/tlsf/image/header.webp" alt="diagram of a TLSF memory block header" width="100%"/>
</div>

TLSF implementations for 32-bit (or wider) processors may place the block type bit at the start of the word rather than at the end (as proposed here). This makes sense when data alignment must be guaranteed (4-byte words, for example), since it frees two non-significant bits at the start of the word.   
In the implementation proposed for the 6809, using the sign bit is preferable because it allows a faster test of the block type. It also keeps byte-accurate allocation (above the minimum of 4).

#### Storage of the indexing data

When a free block is created or removed in the *memory pool*, the indexing data must be updated. 

Here is an example of how a block size of 781 bytes breaks down into first-level (fl) and second-level (sl) indexes:
```
0000001 1000 01101 = x030D = 781 bytes  
_______ ____
  fl=9  sl=8
(MSB position) (value)
```

First-level indexing (fl) classifies the block size (minimum 4) by power of 2 into 13 levels, from fl=3 to fl=15.   

The table below shows the block sizes indexed by each first-level value (fl).   

<div class="row">
    <img loading="lazy" decoding="async" src="/tlsf/image/fl-sizes.png" alt="table of TLSF first-level (FL) sizes" width="30%"/>
</div>

This result is obtained with two operations:
- a call to the Bit Scan Reverse routine, which computes the position of the most significant bit in the block size (the fl value).
- applying a minimum threshold to the fl value. The value 3 is used for any block size below 16 (the first 4 bits are used by the second-level index).

The Bit Scan Reverse routine is implemented as follows:
```
;-----------------------------------------------------------------
; tlsf.bsr
; input  REG : [tlsf.bsr.in] 16bit integer (1-xFFFF)
; output REG : [B] number of leading 0-bits
;-----------------------------------------------------------------
; Bit Scan Reverse (bsr) in a 16 bit integer,
; searches for the most significant set bit (1 bit).
; Output number is bit position from 0 to 15.
; A zero input value will result in an unexpected behaviour,
; value 0 will be returned.
;-----------------------------------------------------------------
tlsf.bsr.in fdb 0 ; input parameter
tlsf.bsr
        lda   tlsf.bsr.in
        beq   @lsb
@msb
        ldb   #types.WORD_BITS-1
        bra   >
@lsb
            lda   tlsf.bsr.in+1
            ldb   #types.BYTE_BITS-1
!       bita  #$f0
        bne   >
            subb  #4
            lsla
            lsla
            lsla
            lsla
!       bita  #$c0
        bne   >
            subb  #2
            lsla
            lsla
!       bmi   >
            decb
!       rts
```
Second-level indexing (sl) classifies the block size linearly into 16 levels for each first level (fl).   

**Example:** For level fl=5, all values indexed by the second level lie between 2^5 and 2^6-1, i.e. 32 to 63. There are 16 possible levels for sl, so 32/16=2 values per sl level.
The values are therefore:
- fl:5,sl:0 [32,33]
- fl:5,sl:1 [34,35]
...
- fl:5,sl:15 [62,63]

The table below shows every possible fl/sl pair. For each pair, the head of a linked list is stored. This linked list only contains free blocks whose minimum size is shown in the table (the maximum size is not shown for readability; it is the value of the next cell minus 1).   
Note: the special cases where indexing is exact (no range of values) are shown in green.

<div class="row">
    <img loading="lazy" decoding="async" src="/tlsf/image/head-matrix.webp" alt="diagram of the TLSF free-list head matrix" width="100%"/>
</div>