## Contents

* [Introduction](#introduction)
* [`%SVC` PASS How-To](#svc-pass-how-to)
* [Understanding Parameter Structures](#understanding-parameter-structures)
* [`%SVC` Usage in PASS](#svc-usage-in-pass)
    * [`SVC` Type 0 (0x00)](#svc-type-0-0x00)
    * [`SVC` Type 1 (0x01)](#svc-type-1-0x01)
    * [`SVC` Type 2 (0x02)](#svc-type-2-0x02)
    * [`SVC` Type 3 (0x03)](#svc-type-3-0x03)
    * [`SVC` Type 4 (0x04)](#svc-type-4-0x04)
    * [`SVC` Type 5 (0x05)](#svc-type-5-0x05)
    * [`SVC` Type 6 (0x06)](#svc-type-6-0x06)
    * [`SVC` Type 7 (0x07)](#svc-type-7-0x07)
    * [`SVC` Type 8 (0x08)](#svc-type-8-0x08)
    * [`SVC` Type 9 (0x09)](#svc-type-9-0x09)
    * [`SVC` Type 10 (0x0A)](#svc-type-10-0x0A)
    * [`SVC` Type 11 (0x0B)](#svc-type-11-0x0B)
    * [`SVC` Type 12 (0x0C)](#svc-type-12-0x0C)
    * [`SVC` Type 13 (0x0D)](#svc-type-13-0x0D)
    * [`SVC` Type 14 (0x0E)](#svc-type-14-0x0E)
    * [`SVC` Type 15 (0x0F)](#svc-type-15-0x0F)
    * [`SVC` Type 16 (0x10)](#svc-type-16-0x10)
    * [`SVC` Type 17 (0x11)](#svc-type-17-0x11)
    * [`SVC` Type 18 (0x12)](#svc-type-18-0x12)
    * [`SVC` Type 19 (0x13)](#svc-type-19-0x13)
    * [`SVC` Type 20 (0x14)](#svc-type-20-0x14)
    * [`SVC` Type 21 (0x15)](#svc-type-21-0x15)
    * [`SVC` Type 22 (0x16)](#svc-type-22-0x16)
    * [`SVC` Type 23 (0x17)](#svc-type-23-0x17)
    * [`SVC` Type 24 (0x18)](#svc-type-24-0x18)
    * [`SVC` Type 25 (0x19)](#svc-type-25-0x19)
        * [Request Type 1, Op Type 1](#request-type-1-op-type-1)
        * [Request Type 1, Op Type 2](#request-type-1-op-type-2)
        * [Request Type 1, Op Type 3](#request-type-1-op-type-3)
        * [Request Type 1, Op Type 4](#request-type-1-op-type-4)
        * [Request Type 2, Op Type 1](#request-type-2-op-type-1)
        * [Request Type 2, Op Type 2](#request-type-2-op-type-2)
        * [Request Type 3](#request-type-3)
    * [`SVC` Type 26 (0x1A)](#svc-type-26-0x1A)
    * [`SVC` Type 27 (0x1B)](#svc-type-27-0x1B)
    * [`SVC` Type 28 (0x1C)](#svc-type-28-0x1C)
    * [`SVC` Type 29 (0x1D)](#svc-type-29-0x1D)
    * [`SVC` Type 30 (0x1E)](#svc-type-30-0x1E)
    * [`SVC` Type 31 (0x1F)](#svc-type-31-0x1F)
    * [`SVC` Type 32 (0x20)](#svc-type-32-0x20)
    * [`SVC` Type 33 (0x21)](#svc-type-33-0x21)
    * [`SVC` Type 34 (0x22)](#svc-type-34-0x22)
    * [`SVC` Type 35 (0x23)](#svc-type-35-0x23)
    * [`SVC` Type 36 (0x24)](#svc-type-36-0x24)
    * [`SVC` Type 37 (0x25)](#svc-type-37-0x25)
    * [`SVC` Type 38 (0x26)](#svc-type-38-0x26)
    * [`SVC` Type 39 (0x27)](#svc-type-39-0x27)
    * [`SVC` Type 40 (0x28)](#svc-type-40-0x28)
    * [`SVC` Type 41 (0x29)](#svc-type-41-0x29)
    * [`SVC` Type 42 (0x2A)](#svc-type-42-0x2A)
    * [`SVC` Type 43 (0x2B)](#svc-type-43-0x2B)
    * [`SVC` Type 44 (0x2C)](#svc-type-44-0x2C)
    * [`SVC` Type 45 (0x2D)](#svc-type-45-0x2D)
    * [`SVC` Type 46 (0x2E)](#svc-type-46-0x2E)
    * [`SVC` Type 47 (0x2F)](#svc-type-47-0x2F)
    * [`SVC` Type 48 (0x30)](#svc-type-48-0x30)
    * [`SVC` Type 49 (0x31)](#svc-type-49-0x31)
    * [`SVC` Type 52 (0x34)](#svc-type-52-0x34)
    * [`SVC` Type 126 (0x78)](#svc-type-126-0x78)
* [`SVC` Processing By FCOS](#svc-processing-by-fcos)
* [`%SVCI` vs `%SVC`](#svci-vs-svc)
* [`%SVC` Usage in BFS](#svc-usage-in-bfs)

## Introduction

Documentation about the HAL/S `%SVC` macro and the related AP-101S instruction `SVC` that's adequate for creating AP-101S emulators suitable for use with Space Shuttle flight software is not available anywhere, in so far as I'm aware, so I thought it might be useful to collect what little we understand or can guess about it in wiki form as it's discovered.  

First, the easy stuff:  In general, an `%SVC(n)` invocation in HAL/S compiles essentially directly to an invocation of the AP-101S instruction `SVC`.  

The `SVC` instruction ("supervisor call") itself is documented somewhat in the [Space Shuttle Model AP-101S Principles of Operation](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=200).  Basically, what the "supervisor call" does is to trigger an interrupt, and what the interrupt service routine is supposed to do when that happens is the part that's not documented, i.e. the part we try to understand here.

## `%SVC` PASS How-To

Here's how `%SVC` works in PASS. For BFS, you should instead see the section ["`%SVC` Usage in BFS"](#svc-usage-in-bfs) below.

A HAL/S statement like `%SVC(n)` is processed by the compiler like this:

* `n` represents a structure in which the first halfword is a code indicating the type of service requested, and the other fields of the structure provide the parameters for processing that service.  
* The compiler's AP-101S code-generator emits a `SVC` instruction whose operand is a pointer to the structure `n` described above.

> **Note**: It occasionally happens in PASS/PFS that in `%SVC(n)`, `n` is simply an integer literal representing the `SVC` type.  `SVC` types are all numbers in the range 0-255, and any such literal would be processed by the HAL/S compiler by storing it in memory (as a 16-bit `INTEGER`), and presenting its _address_ as the actual argument to `%SVC(...)`.  Thus at the AP-101S assembly-language level of the `SVC` instruction, it still corresponds to the description given above where `n` is a structure ... but a structure containing a single halfword field.  In other words, using just an integer literal for `n` could be appropriate if the service required no additional data beyond the service type.

> **Note**: Since `SVC` types are all in the numerical range of 0-255, but the halfword holding the `SVC` type is 16 bits as described above, some `SVC` types save a little memory by using the MSB of the halfword to hold some additional data.  So strictly speaking, only the LSB of the first halfword gives the `SVC` type.

> **Note**: There are also a few `SVC` types in which there are subservices specified by additional fields in the parameter structure.

Typically in PASS/PFS, the structure declarations and `%SVC` invocations are implemented by macros that hide the complexity from the programmer, while simultaneously but less-helpfully hiding it also from us.  That's really irrelevant for someone implementing the service in an emulator, since only the layout of the parameter data in memory is significant in that context, but it's very relevant in doing whatever reverse engineering is needed to figure out what the services are supposed to be in the first place and how the parameter data pertains to that task.

As an illustration, consider the example of I/O via `SVC`.  From the viewpoint of the PASS/PFS coder, I/O operations are not handled via `%SVC(n)`, but rather by `DIO(n)` statements.  However, `DIO` is really just defined (via include-file IOMACS.hal) as
<pre>
  REPLACE DIO(SN) BY "%SVC (SN)" ;                                      000008  
</pre>
so the coder is being tricked into using `%SVC` ... in a nice way.

A sample invocation of `DIO(n)` might be the following,
<pre>
      DIO(CDIV_DATA_WRT); /* WRITE AFTER CHECKSUM SVC CALL */           022400CE
</pre>
There are many possibilities for `n` other than `CDIV_DATA_WRT`.  However, confining our attention in this example just to `CDIV_DATA_WRT`, it's defined by the statement
<pre>
  MMURMUW(CDIV_DATA_WRT,0,VMM_NAME1,VMM_NAME1-STRUCTURE,                011100CF
  VMM_CMPLT,NO_WATE,STAT,0,BIN'001' )                                   011101CF
  ;                                                                     011100CF
</pre>
whose immediate meaning is obscured by the use of the macro `MMURMUW`, which is defined as
<pre>
  REPLACE MMURMUW(SN, WDCT, LOC, ATRB, EVNT, WTFLG, STFLG, BLK, MFID) BY000111  
  "STRUCTURE `SN`_PL RIGID DENSE: 1 DSVCNO INTEGER, 1 DUNUSED BIT(3),   000112  
 1 DNOCS BIT(1),                                                        000113  
 1 DRMTE BIT(1), 1 DSYNT BIT(1), 1 DCOMF BIT(1), 1 DICCR BIT(1),        000114  
 1 DTTAG BIT(1), 1 DWAIT BIT(1), 1 DPRTR BIT(1), 1 DSTRQ BIT(1),        000115  
 1 DOTTY BIT(1), 1 DMFID BIT(3), 1 DDEV INTEGER, 1 DOPCODE INTEGER,     000116  
 1 DPRIO INTEGER, 1 DWDCT INTEGER, 1 DLOC NAME ATRB, 1 DEVNT NAME       000117  
   EVENT LATCHED, 1 DBLOCK INTEGER;                                     000118  
 DECLARE SN `SN`_PL-STRUCTURE INITIAL(IOSVC,OFF,OFF,ON,OFF,OFF,OFF,OFF, 000119  
   WTFLG,ON,STFLG,ON,MFID,MMUDEV,MMUWCD,MMUPRI,WDCT,NAME(LOC),          000120  
   NAME(EVNT),BLK)" ;                                                   000121  
</pre>
And there are a few other macros thrown in there too, such as `REPLACE IOSVC BY "24"`, but this example is getting rather lengthy, so I won't pursue all of those to their ultimate definitions here.

Pulling all of that altogether, after expansions of all the macros, the invocation of `%SVC(CDIV_DATA_WRT)` really looks like this (as cleaned up a bit for readability:
<pre>
 STRUCTURE CDIV_DATA_WRT_PL RIGID DENSE: 
     1 DSVCNO INTEGER,  /* 24 */
     1 DUNUSED BIT(3),
     1 DNOCS BIT(1),
     1 DRMTE BIT(1), 
     1 DSYNT BIT(1), 
     1 DCOMF BIT(1), 
     1 DICCR BIT(1),
     1 DTTAG BIT(1), 
     1 DWAIT BIT(1), 
     1 DPRTR BIT(1), 
     1 DSTRQ BIT(1),
     1 DOTTY BIT(1), 
     1 DMFID BIT(3), 
     1 DDEV INTEGER, 
     1 DOPCODE INTEGER,
     1 DPRIO INTEGER, 
     1 DWDCT INTEGER, 
     1 DLOC NAME VMM_NAME1-STRUCTURE, 
     1 DEVNT NAME EVENT LATCHED, 
     1 DBLOCK INTEGER;
 DECLARE CDIV_DATA_WRT CDIV_DATA_WRT_PL-STRUCTURE 
         INITIAL(24,OFF,OFF,ON,OFF,OFF,OFF,OFF,
         VMM_CMPLT,ON,ON,ON,BIN'001',11,5,000,
         0,NAME(VMM_NAME1),NAME(VMM_CMPLT),0); 
 ...
 %SVC(CDIV_DATA_WRITE); /* SVC 24 */
</pre>
Recall that in Intermetrics HAL/S, the `INTEGER` datatype is a halfword (16 bits).  So as I posited earlier, the very first halfword of the structure `n` does indeed contain the `SVC` type in this example, namely 24.

> **Aside**:  Service 24 is actually much more complex than this, by the way, because in this example I only followed one of the many paths for tracking down the parameter structure.  [When service 24 is discussed below in more detail](#svc-type-24-0x18), you'll see many other slightly-different parameter structures used for it, as governed by the `DDEV` and `DOPCODE` fields, depending on the exact sub-service desired.

Thus:  The interrupt-service routine triggered by `%SVC(CDIV_DATA_WRT)` would be expected to:

1. Follow the address it's given as an operand to find the actual parameter structure.
2. Looking at the LSB of the first halfword of the parameter structure, see which particular service type is requested.
3. Knowing what type of parameter structure is used for each service type, it should do whatever's required based on the parameters in the fields of that structure. 

## Understanding Parameter Structures

> **Note**:  In this section I'll be talking about some things which are implementation-specific, even though the documentation I refer to may not be fully implementation-specific.  To be clear, when I say "HAL/S" in this section, I mean specifically the Intermetrics implementation of the HAL/S compiler for the AP-101 CPU.

On this wiki page, we describe the parameter structures used for the HAL/S `%SVC` statement in HAL/S terms.  However, an AP-101S emulator implementing an emulated `SVC` instruction needs to understand how the parameters needed by `SVC` are laid out in memory, rather than to understand them in an abstract HAL/S manner.  That's what I intend to cover in this section, in which we view the AP-101S "memory" as an array of 8-bit bytes.  Depending on the computer language in which an AP-101S emulator may be written, of course, it may be possible for the memory to be modeled in other ways; in C, for example, it would be possible to model memory as an array of `uint16_t` 16-bit "words".  If you have done so, you'll need to adapt the byte-based explanation given here to match the memory model used in your emulator.

With that said, memory addresses in any model of the AP-101S CPU necessarily point to _halfwords_ aligned on 16-bit boundaries.  I.e., the address provided as the operand of an AP-101S `SVC` instruction would have to be multiplied by 2 in order to point to the correct location in our byte-based memory model.

Parameter structures for `SVC` instructions vary widely, depending on the particular service number.  But in explaining how these parameter structures map to the memory model, we'll continue using the sample structure for service 24 that was introduced in the preceding section, since we can illustrate all of the important points using it.  Again, here is that structure, as defined in the HAL/S source code:
<pre>
 STRUCTURE CDIV_DATA_WRT_PL RIGID DENSE: 
     1 DSVCNO INTEGER,                /* halfword */
     1 DUNUSED BIT(3),                /* <b>A</b> */
     1 DNOCS BIT(1),                  /* <b>B</b> */
     1 DRMTE BIT(1),                  /* <b>C</b> */ 
     1 DSYNT BIT(1),                  /* <b>D</b> */ 
     1 DCOMF BIT(1),                  /* <b>E</b> */ 
     1 DICCR BIT(1),                  /* <b>F</b> */
     1 DTTAG BIT(1),                  /* <b>G</b> */ 
     1 DWAIT BIT(1),                  /* <b>H</b> */ 
     1 DPRTR BIT(1),                  /* <b>I</b> */ 
     1 DSTRQ BIT(1),                  /* <b>J</b> */
     1 DOTTY BIT(1),                  /* <b>K</b> */ 
     1 DMFID BIT(3),                  /* <b>L</b> */ 
     1 DDEV INTEGER,                  /* halfword */
     1 DOPCODE INTEGER,               /* halfword */
     1 DPRIO INTEGER,                 /* halfword */
     1 DWDCT INTEGER,                 /* halfword */
     1 DLOC NAME VMM_NAME1-STRUCTURE, /* halfword */
     1 DEVNT NAME EVENT LATCHED,      /* halfword */
     1 DBLOCK INTEGER;                /* halfword */
</pre>
(The significance of the **bolded** comments will be clear in a moment.)

The most important thing to understand is the nature of the qualifiers `RIGID` and `DENSE`, which to the best of my knowledge are applied to _all_ parameter structures used for `%SVC`.  (Or more accurately, `DENSE` is sometimes omitted in cases where the structure could not avoid being `DENSE` anyway, which will become clear in a moment.)  The best explanation I've seen is in [section 9 of the _HAL/S Programming Course_](https://www.ibiblio.org/apollo/Shuttle/Courses/Basic%20HAL-S%20Programming%20Course/CourseSlides.pdf#page=410), which is well worth close study.  Beyond explaining just the `RIGID` and `DENSE` qualifiers, it also describes the size (in bits) and format of each datatype.  However, it's a fairly-long discussion there, so let me give you my summary:

* A `RIGID` structure is one in which the ordering of the fields in memory matches those specified in the `STRUCTURE` statement itself.
* A `DENSE` structure is one in which the packing of fields in the structure is optimized to reduce unused space, even if at the expense of ease of access.

In HAL/S, the combined effect of `DENSE RIGID` in a structure is to pack all of the `BIT(n)` fields together into as few halfwords as possible, rather than to allocate a halfword (`n`&le;16) or fullword (16&lt;`n`&le;32) for each of them individually.  In the case of our example structure, this means that the various `BIT(n)` fields will be packed into a single halfword that as a collection of bits would look like:  **AAAB CDEF GHIJ KLLL**, versus being spread across 12 halfwords.  In our example, this nicely fills a complete halfword, but if there had been less than 16 bits, they would have been _right-justified_ in the halfword, so that the most-signicant bits of the halfword would have been 0.  Conversely, `DENSE` does not split any `BIT(n)` fields  across halfwords, so for example, if `DMFID` had been 4 bits (**LLLL**) rather than 3 bits (**LLL**), then there would have been 17 bits in all, and the packing would instead have been two halfwords that looked like 000<b>A AABC DEFG HIJK</b> and  0000 0000 0000 **LLLL**.

How does `DENSE RIGID` affect packing of non-`BIT(n)` variables?  There is essentially no available documentation concerning HAL/S required boundary alignments for the different datatypes, and even less (i.e., zero) about how that alignment applies to fields in `DENSE RIGID` structures.  It's safe to assume that the various halfword datatypes have no alignment requirements.  (I.e., they align on halfword boundaries, and with addresses that can only point to halfwords anyway, there's really no way they can fail to be aligned.)  It appears as well that all parameter structures for `SVC` are flat, i.e. that they have maximum field depth of just 1.  Therefore, we need merely wonder how fullword and doubleword fields of types `INTEGER DOUBLE`, `SCALAR`, and `SCALAR DOUBLE` are aligned.  I should say that to date, I found no services whose parameter structures contain fullword or doubleword fields, so the question may be moot.  With that said, to answer the question we can write some HAL/S test code, compile it, and just see how the resulting data is aligned.  Consider the following HAL/S program:
<pre>
  TEST_RIGID_DENSE: PROGRAM;
      STRUCTURE TEST_STRUCT RIGID DENSE:
          1 DUMMY1 INTEGER,          /* halfword */
          <b>1 ID INTEGER DOUBLE,       /* fullword */</b>
          1 DUMMY2 INTEGER,          /* halfword */
          <b>1 SS SCALAR,               /* fullword */</b>
          1 DUMMY3 INTEGER,          /* halfword */
          <b>1 SD SCALAR DOUBLE;        /* doublword */</b>
      DECLARE S TEST_STRUCT-STRUCTURE
          INITIAL(0, 1234567890, 0, 1.23456789E22,
                  0, 9.87654321E22);
  CLOSE TEST_RIGID_DENSE;
</pre>
And here's the relevant portion of the HAL/S compiler's code-generation report (with some annotations by me in **boldface**):
<pre>
00006                               #DTESTRI CSECT        ESDID= 0003
00006 000008                                 ORG    *+2
00008 0000                                   DC     X'0000'      <b>S.DUMMY1</b>
00009 00000A                                 ORG    *+1          <b>alignment filler</b>
0000A 499602D2                               DC     X'499602D2'  <b>S.ID, aligned on fullword boundary</b>
0000C 0000                                   DC     X'0000'      <b>S.DUMMY2</b>
0000D 00000E                                 ORG    *+1          <b>alignment filler</b>
0000E 5329D42B                               DC     X'5329D42B'  <b>S.SS, aligned on fullword boundary</b>
00010 0000                                   DC     X'0000'      <b>S.DUMMY3</b>
00011 000014                                 ORG    *+3          <b>alignment filler</b>
00014 5414EA15                               DC     X'5414EA15'  <b>S.SD, most-significant fullword, aligned on doubleword boundary</b>
00016 B59D438E                               DC     X'B59D438E'  <b>S.SD, least-significant fullword</b>
</pre>
Or in summary, regardless of the `DENSE` qualification:

* Fullword-datatype fields (`INTEGER DOUBLE`, `SCALAR`) are aligned on fullword boundaries in the parameter structure.
* Doubleword-datatype fields (`SCALAR DOUBLE`) are aligned on doubleword boundaries in the parameter structure.

It is also worth noting that variables declared with the `NAME` qualifier are actually _pointers_ to variables, and that in HAL/S these pointers are themselves all _halfwords_.  A pointer with the value 0x0000 is the NULL-pointer, and doesn't actually point to anything.

Additionally, `EVENT` variables behave in HAL/S essentially like `BIT(1)` (`BOOLEAN`) variables &mdash; i.e., like the least-significant bit of an otherwise empty halfword &mdash; but in the underlying FCOS operating system the extra 15 bits are actually used for something.  Therefore, `EVENT` variables cannot be packed like `BIT(1)` variables are.

And finally I suppose, the really obvious:  

* `INTEGER` is 16-bit, 2's-complement, big-endian
* `INTEGER DOUBLE` is 32-bit, 2's-complement, big-endian
* `SCALAR` is 32-bit IBM Hexadecimal Floating-point
* `SCALAR DOUBLE` is 64-bit IBM Hexadecimal Floating-point

Taken altogether, in our byte-based memory model our sample structure would therefore be laid out bytewise thusly:

0. MSB of `DSVCNO`
1. LSB of `DSVCNO`
2. `DUNUSED`, `DNOCS`, `DRMTE`, `DSYNT`, `DCOMF`, and `DICCR`, packed as the bit pattern **AAAB CDEF**
3. `DTTAG`, `DWAIT`, `DPRTR`, `DSTRQ`, `DOTTY`, and `DMFID`, packed as the bit pattern **GHIJ KLLL**
4. MSB of `DDEV`
5. LSB of `DDEV`
6. MSB of `DOPCODE`
7. LSB of `DOPCODE`
8. MSB of `DPRIO`
9. LSB of `DPRIO`
10. MSB of `DWDCT`
11. LSB of `DWDCT`
12. MSB of `DLOC`
13. LSB of `DLOC`
14. MSB of `DEVNT`
15. LSB of `DEVNT`
16. MSB of `DBLOCK`
17. LSB of `DBLOCK`

## `%SVC` Usage in PASS

Lacking adequate FCOS or PASS documentation to describe all of the `SVC` types and their associated parameter arrays, it falls to us in this section to perform an inventory of all PASS source code, for every `SVC` type that would need to be implemented for an emulator to have full functionality.  That's what we do in the subsections below.

### `SVC` Type 0 (0x00)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 1 (0x01)

* Purpose: HAL/S `SCHEDULE` statement, according to comments in SCHEDULE.asm
* Invocation by AP-101S macro `SCHEDULE`

Parameter structure, I think:
<pre>
* First Byte:  Priority
* Second Byte:  Service code (1)
</pre>

### `SVC` Type 2 (0x02)

* Purpose: Service 3 processes a `SVC` instruction generated by the HAL/S `TERMINATE` statement.  See PASS TERM.asm.
* Invocation by HAL/S macro `MET_SVC(SN)`
* Setup by HAL/S macro `MET_PL`

Parameter structure `SN`:
<pre>
  STRUCTURE MET_SVC_PL  RIGID DENSE:
      1 REQ_TYPE   BIT(8),                                        
      1 SVC_NUM    BIT(8),    /* 3 */
      1 MET_LOC    NAME SCALAR DOUBLE;                            
</pre>

### `SVC` Type 3 (0x03)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 4 (0x04)

* Purpose: Processes a `SVC` instruction generated by the HAL/S `CANCEL` statement.  See PASS CANCEL.asm.
* Invocation by AP-101S macro `CANCEL.

Parameter structure, I think:

* First halfword:  4

### `SVC` Type 5 (0x05)


### `SVC` Type 6 (0x06)

* Purpose: Service 6 is involved in processing `SVC` instructions generated by the HAL/S `WAIT` statement, and specifically wait for &Delta;time.  See PASS WAIT.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 7 (0x07)

* Purpose: Service 7 is involved in processing `SVC` instructions generated by the HAL/S `WAIT` statement, and specifically `WAIT UNTIL`.  See PASS WAIT.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 8 (0x08)

* Purpose: Service 8 is involved in processing `SVC` instructions generated by the HAL/S `WAIT` statement.  See PASS WAIT.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 9 (0x09)

* Purpose: Service 9 is involved in processing `SVC` instructions generated by the HAL/S `WAIT` statement, and specifically `WAIT FOR`.  See PASS WAIT.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 10 (0x0A)

(I'm confused about the difference between service 10 and 11, and may be reading them wrong.)

* Purpose: HAL/S update priority statement, according to comments in UPPRIO.asm.
* Invocation by AP-101S macro `UPPRIO`.

Parameter structure, I think:
<pre>
* First byte:  Priority
* Second byte:  Service code (10)
</pre>

### `SVC` Type 11 (0x0B)

(I'm confused about the difference between service 10 and 11, and may be reading them wrong.)

* Purpose: HAL/S update priority statement, according to comments in UPPRIO.asm.
* Invocation by AP-101S macro `UPPRIO`.

Parameter structure, I think:
<pre>
* First byte:  Priority
* Second byte:  Service code (11)
</pre>

### `SVC` Type 12 (0x0C)

* Purpose: Service 12 processes a `SVC` instruction generated by the HAL/S `SIGNAL` statement.  See PASS file SIGNAL.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 13 (0x0D)

* Purpose: Service 13 processes a `SVC` instruction generated by the HAL/S `SET` statement.  See PASS file RESET.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 14 (0x0E)

* Purpose: Service 14 processes a `SVC` instruction generated by the HAL/S `RESET` statement.  See PASS file RESET.asm.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 15 (0x0F)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 16 (0x10)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 17 (0x11)

* Purpose: I know that the parameter structure has 2 halfwords, and that the service has something to do with `ASL_TM_COORD`.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 18 (0x12)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 19 (0x13)

* Purpose: Overlay memory
* Invocation by HAL/S macro `OVERLAY(NM)`
* Setup by HAL/S macro `OVLYLST`

Parameter structure `NM`:
<pre>
  STRUCTURE `NM`_OVLY RIGID:                                    
      1 OVSRCE  INTEGER,    /* 19 + 256*<i>SOURCE</i>, <i>SOURCE</i=1,2,3,4 */
      1 OVCASE  INTEGER,                                        
      1 OVOPSOV  INTEGER,                                       
      1 OVEVENT NAME EVENT LATCHED,                             
      1 OVSTAT NAME          BIT(16);                           
</pre>

### `SVC` Type 20 (0x14)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 21 (0x15)

* Purpose: Indicates the `CLOSE` of a HAL/S `PROGRAM` or `TASK`.
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 22 (0x16)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 23 (0x17)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 24 (0x18)

* Purpose: Service 24 performs I/O, which means that it echanges data with various devices networked to the computer.  For a reasonably-simple explanation of the network, I'd recommend [section 2.2 of _Data Processing System Workbook_](https://www.ibiblio.org/apollo/Shuttle/DPS%20Workbook.pdf#page=25), though I admit that I don't myself see quite yet how to relate it in detail to service 24.
* Invocation is by HAL/S `DIO(SN)`
* Setup by various HAL/S macros, as described below

Parameter structure `SN` is of the basic form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:                               
      <b>1 DSVCNO INTEGER,               /* I/O SVC NUMBER = 24 */</b>       
      1 DUNUSED BIT(5),               /* UNUSED */               
      1 DSYNT BIT(1),                 /* SYNC TYPE */            
      1 DCOMF BIT(1),                 /* COMFAULT */             
      1 DICCR BIT(1),                 /* Intercomputer Communication (ICC) type request */     
      1 DTTAG BIT(1),                 /* TIME TAG */             
      1 DWAIT BIT(1),                 /* WAIT */                 
      1 DPRTR BIT(1),                 /* PROTECTED TRANSACTION*/ 
      1 DSTRQ BIT(1),                 /* ERROR STATUS */         
      1 DOTTY BIT(1),                 /* OUTPUT I/O */           
      1 DMFID BIT(3),                 /* MAJOR FUNCTION ID */    
      <b>1 DDEV INTEGER,                 /* DEVICE ID */</b>            
      <b>1 DOPCODE INTEGER,              /* OP CODE */</b>              
      1 DPRIO INTEGER,                /* I/O PRIORITY */         
      1 DWDCT INTEGER,                /* WORD COUNT */           
      <i>... sometimes a few additional fields ...</i>
</pre>
However, the service is very complex in that it is actually a collection of a diverse set of related subservices that are selected by parameter-structure fields **`DDEV`** and **`DOPCODE`**.  

Fortunately, [Table 8.2-7 of the _PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf#page=771) is a list of the various device numbers and the operations that apply to them.  By my count, Table 8.2-7 lists some 188 different subservices provided by service 24, though it's probable that they can mostly be implemented in a very regular scheme.  For example, in that table, we find that `DDEV`=2 `DOPCODE`=1 is a GPC-to-GPC "WRT" operation (presumably meaning "write") and `DOPCODE`=2 is a GPC-to-GPC Receive Data Short (RDS) operation.

As you will have noticed above, however, not all of the subservices has identical parameter structures, in that while the block of fields from `DSVCNO` through `DWDCT` is always present, there can be "a few additional fields" following that block.  One thing that Table 8.2-7 does _not_ cover is what those additional fields are.  Hopefully the following supplement to Table 8.7-7 will help to fill that gap a bit, although we seldom have any detailed information about usage of the additional fields which are listed.

|DEV |OP=1 |OP=2 |OP=3 |OP=4 |OP=5 |OP=6 |OP=7 |OP=8 |OP=9 |OP=10|
|----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|1   |     |     |     |     |     |     |     |     |     |     |
|2   |     |     |     |     |     |     |     |     |     |     |
|3   |     |     |     |     |     |     |     |     |     |     |
|4   |     |     |     |     |     |     |     |     |     |     |
|5   |     |     |     |     |     |     |     |     |     |     |
|6   |     |     |     |     |     |     |     |     |     |     |
|7   |     |     |     |     |     |     |     |     |     |     |
|8   |     |     |     |     |     |     |     |     |     |     |
|9   |     |     |     |     |     |     |     |     |     |     |
|10  |     |     |     |     |     |     |     |     |     |     |
|11  |     |     |     |     |     |     |     |     |     |     |
|12  |     |     |     |     |     |     |     |     |     |     |
|13  |     |     |     |     |     |     |     |     |     |     |
|14  |     |     |     |     |     |     |     |     |     |     |
|15  |     |     |     |     |     |     |     |     |     |     |
|16  |     |     |     |     |     |     |     |     |     |     |
|17  |     |     |     |     |     |     |     |     |     |     |
|18  |     |     |     |     |     |     |     |     |     |     |
|19  |     |     |     |     |     |     |     |     |     |     |
|20  |     |     |     |     |     |     |     |     |     |     |
|21  |     |     |     |     |     |     |     |     |     |     |
|22  |     |     |     |     |     |     |     |     |     |     |
|23  |     |     |     |     |     |     |     |     |     |     |
|24  |     |     |     |     |     |     |     |     |     |     |
|25  |     |     |     |     |     |     |     |     |     |     |
|26  |     |     |     |     |     |     |     |     |     |     |
|27  |     |     |     |     |     |     |     |     |     |     |
|28  |     |     |     |     |     |     |     |     |     |     |
|29  |     |     |     |     |     |     |     |     |     |     |
|30  |     |     |     |     |     |     |     |     |     |     |
|31  |     |     |     |     |     |     |     |     |     |     |
|32  |     |     |     |     |     |     |     |     |     |     |
|33  |     |     |     |     |     |     |     |     |     |     |
|34  |     |     |     |     |     |     |     |     |     |     |
|35  |     |     |     |     |     |     |     |     |     |     |
|36  |     |     |     |     |     |     |     |     |     |     |
|37  |     |     |     |     |     |     |     |     |     |     |
|38  |     |     |     |     |     |     |     |     |     |     |
|39  |     |     |     |     |     |     |     |     |     |     |
|40  |     |     |     |     |     |     |     |     |     |     |
|41  |     |     |     |     |     |     |     |     |     |     |
|42  |     |     |     |     |     |     |     |     |     |     |
|43  |     |     |     |     |     |     |     |     |     |     |
|44  |     |     |     |     |     |     |     |     |     |     |
|45  |     |     |     |     |     |     |     |     |     |     |
|46  |     |     |     |     |     |     |     |     |     |     |
|47  |     |     |     |     |     |     |     |     |     |     |
|48  |     |     |     |     |     |     |     |     |     |     |
|49  |     |     |     |     |     |     |     |     |     |     |
|50  |     |     |     |     |     |     |     |     |     |     |
|51  |     |     |     |     |     |     |     |     |     |     |
|52  |     |     |     |     |     |     |     |     |     |     |
|53  |     |     |     |     |     |     |     |     |     |     |
|54  |     |     |     |     |     |     |     |     |     |     |
|55  |     |     |     |     |     |     |     |     |     |     |
|56  |     |     |     |     |     |     |     |     |     |     |
|57  |     |     |     |     |     |     |     |     |     |     |
|58  |     |     |     |     |     |     |     |     |     |     |
|59  |     |     |     |     |     |     |     |     |     |     |
|60  |     |     |     |     |     |     |     |     |     |     |
|61  |     |     |     |     |     |     |     |     |     |     |
|62  |     |     |     |     |     |     |     |     |     |     |
|63  |     |     |     |     |     |     |     |     |     |     |
|64  |     |     |     |     |     |     |     |     |     |     |
|65  |     |     |     |     |     |     |     |     |     |     |
|66  |     |     |     |     |     |     |     |     |     |     |
|67  |     |     |     |     |     |     |     |     |     |     |
|68  |     |     |     |     |     |     |     |     |     |     |
|69  |     |     |     |     |     |     |     |     |     |     |
|70  |     |     |     |     |     |     |     |     |     |     |
|71  |     |     |     |     |     |     |     |     |     |     |
|72  |     |     |     |     |     |     |     |     |     |     |
|73  |     |     |     |     |     |     |     |     |     |     |
|74  |     |     |     |     |     |     |     |     |     |     |
|75  |     |     |     |     |     |     |     |     |     |     |
|76  |     |     |     |     |     |     |     |     |     |     |
|77  |     |     |     |     |     |     |     |     |     |     |
|78  |     |     |     |     |     |     |     |     |     |     |
|79  |     |     |     |     |     |     |     |     |     |     |
|80  |     |     |     |     |     |     |     |     |     |     |

### `SVC` Type 25 (0x19)

* Purpose: Service 25 is more complex than other services, though not as much as service 24 above, in the sense that the functionality is determined not only by the service type (25) given by the first halfword of the parameter structure, but also by a "request" type given by the second halfword of the parameter structure. Indeed, depending on the request type, there may even be differences based on an "op" type given by the _the LSB_ of third halfword as well.
* Invocation by HAL/S macro `CMR(NM)`
* Setup by HAL/S macro `TBD`

The form of the parameter structure `NM` varies depending on the request type and (where used) the op type as described in the following subsections.

#### Request Type 1 Op Type 1

I have no explanation of service 25, request 1, op 1 in plain English, but PASS comments (in CMRMACS.hal) imply that it is a "CONFIGURATION MANAGEMENT REQUEST".  Comments in ARAGPCSW.hal indicate that it may "REDUNDANCY MANAGE THE SYNC DISCRETES AFTER UPDATING THE SVC PARAMETER LIST."

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:
      1  CMSVC  INTEGER,  /* 25 */
      1  CMREQ  INTEGER,  /* 1 */
      1  CMUNUSED BIT(5), /* 0 */
      1  CMBFS  BIT(1),
      1  CMSYNC BIT(1),
      1  CMMM   BIT(1),
      1  CMOP   BIT(8);   /* 1 */
</pre>
In PASS, a couple of structures with this pattern are declared in order to be used with `%SVC(NM)`:

* `AIBV_RM_DSC`, with defaults `CMBFS` = `ON`, `CMSYNC` = `OFF`, `CMMM` = `OFF`.
* `ARAV_SNIN`, with defaults `CMBFS` = `ON`, `CMSYNC` = `OFF`, `CMMM` = `OFF`.

#### Request Type 1, Op Type 2

I have no plain-English description of service 25, request 1, op 2, and there are no uses of it in PASS (as far as I can tell) from which to derive a meaning from program comments.  Of course, that also means there's no reason to implement it either.

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1   CMSVCRD INTEGER,   /* 25 */
      1   CMREQRD INTEGER,   /* 1 */
      1   CMOPRD  INTEGER,   /* 2 */
      1   CMLOCRD NAME ATRB;
</pre>

#### Request Type 1, Op Type 3

I have no plain-English description of service 25, request 1, op 3.

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE: 
      1  CMSVCS  INTEGER,  /* 25 */
      1  CMREQS  INTEGER,  /* 1 */
      1  CMOPS   INTEGER,  /* 3 */
      1  CMASKS  BIT(16),
      1  CMASK2S BIT(16);
</pre>
Several structures of this type are defined in PASS software to act as arguments for `%SVC(NM)`:

* `AIB_DISC_OUT` (AIBGPCLO.hal `GPC_LOCATOR`), with defaults `CMASKS` = 0x0040 and `CMASK2S` = 0x0000.
* `AIB_DISC_OUT` (AIBGPCLO.hal or ARAGPCSW.hal `GPC_SWITCH_MONITOR`), with defaults `CMASKS` = 0x0100 and `CMASK2S` = 0x0000.

#### Request Type 1, Op Type 4

I have no plain-English description of service 25, request 1, op 3.

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:
      1  CMSVCRS INTEGER,  /* 25 */
      1  CMREQRS INTEGER,  /* 1 */
      1  CMOPRS  INTEGER,  /* 4 */
      1  CMASKRS BIT(16),
      1  CMASK2RS BIT(16);
</pre>
Several structures of this type are defined in PASS software to act as arguments for `%SVC(NM)`:

* `AIBV_RSET_DISC` (AIBGPCLO.hal `GPC_LOCATOR`), with defaults `CMASKRS` = 0x0100 and `CMASK2RS` = 0x0000.
* `ARAV_RSET_DISC` (ARAGPCSW.hal `GPC_SWITCH_MONITOR`), with defaults `CMASKRS` = 0x0100 and `CMASK2RS` = 0x0000.

#### Request Type 2, Op Type 1

I have no plain-English description of service 25, request 2, op 1, but comments in VCMCSLMT.hal refer to it as "SET/RESET FAIL DISCRETE".

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1    CMSVCEX INTEGER,  /* 25 */
      1    CMREQEX INTEGER,  /* 2 */
      1    CMOPEX  INTEGER,  /* 1 */
      1    CMASKEX BIT(16);
</pre>
Several structures of this type are defined in PASS software to act as arguments for `%SVC(NM)`:

* `CVCV_SFD` (CVGGTSCO.hal), with default `CMASKEX` = 0x0000
* `ARC_DISCRETE_PARMS` (ARCGPC.hal `GPC_RECONFIGURATION`), with default `CMASKEX` = 0x0000
* `ARC_CAM_CLEAR` (ARCGPC.hal `GPC_RECONFIGURATION`), with default `CMASKEX` = 0x0000
* `ARF_CAM_CLEAR` (ARFDPSCO.hal `GPC_MEMORY_ITEM_PROCESSOR`), with default `CMASKEX` = 0x0000


#### Request Type 2, Op Type 2

This is set up by the HAL/S macro `SETCAMIN` (CAMIMACS.hal).  Comments in VCMSLMT.hal refer to `SETCAMIN` as the  "LOAD TEST REGISTER MACRO".  The [_PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf#page=988) says the following, which may be related,

> "THE IOP VOTER FAIL LATCH IS SET BY THE HARDWARE RM VOTER LOGIC WHENEVER TWO OR MORE FAIL VOTE DISCRETES ARE RECEIVED. THIS LATCH CAN ALSO BE SET BY SOFTWARE BY USING THE PROGRAM CONTROLLED OUTPUT (PCO) “LOAD TEST REGISTER.” THE FAIL LATCH SIGNAL GENERATES A CPU EXT. 0 INTERRUPT."

although ARCGPC.hal merely says more mildly "TURN OFF FAIL DISCRETES".  

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1    CMSVCIN INTEGER,  /* 25 */
      1    CMREQIN INTEGER,  /* 2 */
      1    CMOPIN  INTEGER,  /* 2 */
      1    CMASKIN BIT(16);
</pre>
Several structures of this type are defined in PASS software to act as arguments for `%SVC(NM)`:

* `CVCV_VTR_LD` (CVGGTSCO.hal), with default `CMASKIN` = 0x0000
* `ARC_CAM_DIA` (ARCGPC.hal `GPC_RECONFIGURATION`), with default `CMASKIN` = 0x0000
* `ARF_CAM_DIA` (ARFDPSCO.hal `GPC_MEMORY_ITEM_PROCESSOR`), with default `CMASKIN` = 0x0000

#### Request Type 3

I have no plain-English description of service 25, request 3.

The parameter structure `NM` has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1  CMSVC  INTEGER,  /* 25 */
      1  CMREQ  INTEGER;  /* 3 */
</pre>

A single structure of this time is declared for use as an argument to `%SVC(NM)`:

* `RESET_TRACE` (ARFDPSCO.hal `GPC_MEMORY_ITEM_PROCESSOR`)

### `SVC` Type 26 (0x1A)

* Purpose: TBD
* Invocation by HAL/S macro `PGMMOD(SN)`
* Setup by HAL/S macro `PMODLIST`

Parameter structure `SN`:
<pre>
  STRUCTURE `SN`_PL RIGID: 
      1 DFLGSVC INTEGER,   /* 26 + BIT'0<b>ILSDBRP</b>00000000' */
      1 DPMLEN INTEGER,
      1 DPMSTRT INTEGER DOUBLE, 
      1 DPMDATI NAME INTEGER,
      1 DPMDATID NAME INTEGER DOUBLE, 
      1 DPMDATS NAME SCALAR,
      1 DPMDATSD NAME SCALAR DOUBLE, 
      1 DPMDATB NAME BIT(16);
</pre>
The bitflags in the MSB of the `DFLGSVC` field have the following interpretations:

* <b>`P`</b>: 1 = protect, 0 = no protect
* <b>`W`</b>: 1 = read, 0 = write
* <b>`B`</b>: `BIT` type (reset)
* <b>`D`</b>: `SCALAR DOUBLE` type
* <b>`S`</b>: `SCALAR` type
* <b>`L`</b>: `INTEGER DOUBLE` type
* <b>`I`</b>: `INTEGER` type
* **Note**:  If <b>`ILSD`</b>==0000, then <b>`BIT`</b> type (set)

### `SVC` Type 27 (0x1B)

* Purpose:  According to comments in SYNCMACS.hal, "ZERO[ES] SYNC DISCRETES WHEN GOING TO STANDBY TO PREVENT OTHER GPC'S IN THE REDUNDANT SET FROM GETTING A FAIL_TO_SYNC CONDITION.  THIS SVC MUST BE ISSUED IMMEDIATELY UPON DETECTION OF A STANDBY CONDITION.
* Invocation by HAL/S macro `ZSD(NM)`
* Setup by HAL/S macro `ZERO_DISCRETES(NM)`

Parameter structure:  There is no parameter data other than the service code itself.

### `SVC` Type 28 (0x1C)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 29 (0x1D)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 30 (0x1E)

* Purpose: INITIAL SSIP SYNC, according to comments in SYNCMACS.hal.  SSIP=Systems Software Interface Processing.
* Invocation by HAL/S macro `ISR(NM)`
* Setup by HAL/S macro `INITSYNC(NM)`

Parameter structure:  There is no parameter data other than the service code.

### `SVC` Type 31 (0x1F)

* Purpose: MTU UPDATE MANAGEMENT, according to comments in TMPMACS.hal.  MTU=Master Timing Unit
* Invocation by HAL/S macro `UPDATE_MTU(NM)`
* Setup by HAL/S macro `MTU_UPDATE`

Parameter structure `NM`:
<pre>
   STRUCTURE MTU_UPDAT_STRUCT RIGID DENSE:                        
       1 TYPE_IND BIT(8),                                          
       1 SVC_NUM  BIT(8),                /* 31 */                
       1 UPDAT_EVNT NAME EVENT LATCHED,                            
       1 MTU_ACCUM INTEGER,                                        
       1 COINC_TIME INTEGER,                                       
       1 UPDAT_TIME SCALAR DOUBLE,                                 
       1 MET_DELTA SCALAR DOUBLE;                                  
</pre>

As far as the `TYPE_IND` field is concerned, the following values are allowed (with the ones **boldfaced** being those I've verified are actually used in PASS):
<pre>
         <b>REPLACE RESET_MET BY  "HEX'01'"  ;</b>                             
         REPLACE UPDAT_MET BY  "HEX'02'"  ;                             
         <b>REPLACE UPDAT_GMT BY  "HEX'03'"  ;</b>                             
         REPLACE INIT_GMT  BY  "HEX'04'"  ;                             
         REPLACE MASTER_RESET BY  "HEX'05'";                            
</pre>

### `SVC` Type 32 (0x20)

* Purpose: MTU REDUNDANCY MANAGEMENT SERVICES, according to comments in TMPMACS.hal.  MTU=Master Timing Unit
* Invocation by HAL/S macro `TIME_MGT(NM)`
* Setup by HAL/S macro `MTU_RM`

Parameter structure `NM`:
<pre>
  STRUCTURE MTU_RM_STRUCT RIGID DENSE:                           
      1 TYPE_IND BIT(8),                                          
      1 SVC_NUM  BIT(8),                                          
      1 RM_EVNT NAME EVENT LATCHED;                               
</pre>

As far as the `TYPE_IND` field is concerned, the following values are allowed (and all of which are actually used in PASS):
<pre>
         REPLACE INIT_SC   BY  "HEX'01'"  ;                             
         REPLACE INIT_SSIP BY  "HEX'02'"  ;                             
         REPLACE MTU_TMP   BY  "HEX'03'"  ;                             
</pre>

### `SVC` Type 33 (0x21)

* Purpose: OPS cancellation
* Invocation by HAL/S macro `OPSCANCL(SN)`
* Setup by HAL/S macro `OPSCANPL`

Parameter structure `SN`:
<pre>
  STRUCTURE OPSCAN_SVC_PLTEMP RIGID:
      1   DCNTSVC INTEGER,    /* 33 */
      1   DMFID INTEGER,                                                 
      1   DPROG NAME OPSCAN_PDE_PLTEMP-STRUCTURE;                        
</pre>
Here,
<pre>
  STRUCTURE OPSCAN_PDE_PLTEMP RIGID:
      1   DPGM  NAME PROGRAM;
</pre>

### `SVC` Type 34 (0x22)

There's more confusion than usual about service 34, as I've come up with two seemingly-incompatible sets of data about it.  I've yet to resolve the conflict.

#### Data 1

* Purpose: TBD
* Invocation by HAL/S macro `STBY_CLEANUP(NM)`
* Setup by HAL/S macro `SYS_CLEAN_UP(NM)`

Parameter structure `NM`:
<pre>
  STRUCTURE NM_CLEANUP RIGID DENSE:
      1  SVCNO   INTEGER;   /* 34 */
</pre>

#### Data 2

* Purpose: Used by the HAL/S `RUNTIME` function, according to comments in RUNTIME.asm.  `RUNTIME`, according to the [_PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/HAL_S%20Programmers%20Guide%20Nov%202005.pdf#page=170) is a "built-in or library function ... of utility in constructing real time programs ... [that] returns the current value of real time as a scalar, in seconds".
* Invocation by AP-101S macro `RUNTIME`

Parameter structure, I think, consists of just the halfword 34.

### `SVC` Type 35 (0x23)

* Purpose: I cannot describe the purpose of service 35 in plain English, but in PASS lingo it's described as "DATA PATH MASK MANAGEMENT", and as far as I know is used only in the so-called GPC switch monitor (ARAGPCSW.hal) via the `DO_MSK_MGMT` macro.
* Invocation by HAL/S macro `DO_MSK_MGMT(NM)`
* Setup by HAL/S macro `BDPMSK`

Parameter structure `NM`:
<pre>
  STRUCTURE MSK_STRUCT RIGID DENSE:  
      1  REQ_TYPE BIT(8),
      1  SVC_NUM  BIT(8),    /* 35 */    
      1  VAR_DATA  INTEGER;  /* defaults to 0 at power-up */
</pre>
This is one of those cases [mentioned earlier](#svc-how-to) in which the service type is confined to the LSB (`SVC_NUM`) of the first halfword of the parameter structure, while the MSB (`REQ_TYPE`) is used as an additional data byte, namely one of the following:
<pre>
         <b>REPLACE  SET_BUS          BY "HEX'81'";                        007000AA</b>  ARAV_SETLDB
         REPLACE  SET_STRNG        BY "HEX'83'";                        009000AA
         REPLACE  RESET_BUS        BY "HEX'01'";                        011000AA
         REPLACE  RESET_STRNG      BY "HEX'03'";                        013000AA
         REPLACE  BFCS_DISENG      BY "HEX'34'";                        014000AF
         <b>REPLACE  RESET_CRT        BY "HEX'31'";                        014100AF</b>  ARAV_RSETCRT
         <b>REPLACE  RESET_PLB        BY "HEX'38'";                        014200AF</b>  ARAV_RSETPL
         REPLACE  SET_CRT          BY "HEX'A1'";                        014300AG
         REPLACE  SET_PLB          BY "HEX'A8'";                        014400AG
         <b>REPLACE  RESET_BFS_FC     BY "HEX'39'";                        018500AG</b>  ARAV_RSETFC
         <b>REPLACE  IO_TERM_TO_NORM  BY "HEX'F9'";                        018600AH</b>  ARAV_IOTERM
</pre>
The associated structures, used as arguments for `%SVC(NM)` are noted above at the far right.  I've verified that the **bolded** above are used in PASS.

I presume that the `VAR_DATA` field of the parameter structure is used to specify stuff such as _which_ CRT is affected, but I have no explicit description of how it's used.  I do find that `VAR_DATA` is set to various values in PASS, in ways that hint at the usage:
<pre>
 ARAV_SETLDB.VAR_DATA=12;          /* MASK LDB1   DR25153   */          005930BR
 ARAV_SETLDB.VAR_DATA=13;          /* MASK LDB2   DR25153   */          005950BR
 ARAV_RSETCRT.VAR_DATA = 5 + J;                                         011800BJ (J = 1 TO 3)
</pre>
Recall that "LDB" may stand for Launch Data Bus,

### `SVC` Type 36 (0x24)

* Purpose: I have no explanation of service type 36 in plain English, but PASS comments imply that it's used for "BUS RECONFIGURATION".
* Invocation by HAL/S macro `RECONFIG(NM)`
* Setup by HAL/S macro `BUS_RECON`

Parameter structure `NM`:
<pre>
  STRUCTURE BUS_RECON_STRUCT RIGID DENSE:  
      1  TYPE_IND BIT(8),
      1  SVC_NUM BIT(8),              /* 36 */
      1  EVNT_PTR NAME EVENT LATCHED,   
      1  VAR_DATA1  INTEGER,          /* 0 */
      1  VAR_DATA2  INTEGER;          /* 0 */
</pre>
This is one of those cases [mentioned earlier](#svc-how-to) in which the service type is confined to the LSB (`SVC_NUM`) of the first halfword of the parameter structure, while the MSB (`TYPE_IND`) is used as an additional data byte, namely one of the following,
<pre>
         <b>REPLACE RESET_BPM_BUS    BY  "HEX'01'";                        008000AE</b>  DIR_PARMS
         <b>REPLACE RESET_BPM_STRNG  BY  "HEX'02'";                        009000AE</b>  DIR_PARMS
         REPLACE RESET_BPM_ALL    BY  "HEX'03'";                        010000AE
         <b>REPLACE ASGN_BUS         BY  "HEX'04'";                        011000AE</b>  AIBV_ASGN_BUS, ASGN_BUS_PARMS
         <b>REPLACE ASGN_STRNG       BY  "HEX'05'";                        012000AE</b>  AIBV_ASGN_STRNG, ASGN_STRNG_PARMS
         <b>REPLACE RESET_STRNG_ALL  BY  "HEX'06'";                        012500AG</b>  ARC_RESET_STRNG_ALL
         <b>REPLACE MODE_STRNG       BY  "HEX'08'";                        013000AE</b>  MODE_PARMS
         <b>REPLACE CORRECT_MODING_AND_BFS BY "HEX'07'";                   014000AG</b>  AIBV_MODING_BFS
         <b>REPLACE ASGN_BUS_W_DELAY BY  "HEX'09'";                        015000AG</b>  ASGN_BUS_W_DELAY_PARMS
         <b>REPLACE  TOGGLE_LDB BY  "HEX'0A'";                             016200AC</b>  DGE_TOG_LDB, VAA_LDB_SEL, VKI_LDB_SEL, AIBV_TOGGLE_LDB, AIEV_BUS_ENA
         <b>REPLACE  SELECT_SRB_LDB  BY  "HEX'0B'";                        016400AC</b>  VBDV_BUS_SELECT
         <b>REPLACE  SELECT_POLLING_GPC BY  "HEX'0C'";                     016600AC</b>  LDB_REC
         <b>REPLACE RESET_BUS_ALL    BY  "HEX'0D'";                        016700AG</b>  ARC_RESET_BUS_ALL
         <b>REPLACE TOG_BUF_ASGN     BY  "HEX'0E'";                        016800AG</b>  AIBV_TOGGLE_BUF, ARAV_BUS_ENA, TOG_BUF_PARMS, DM5V_PCMMU, DM6V_PCMMU
         <b>REPLACE RESET_MTU_NSP    BY  "HEX'0F'";                        016900AG</b>  RESET_MTU_NSP_PARMS
         <b>REPLACE SET_BFS_PL       BY  "HEX'10'";                        016910AG</b>  ARAV_SETPL
         <b>REPLACE SET_BFS_DEU      BY  "HEX'11'";                        016920AG</b>  ARAV_SETCRT
</pre>
I have verified that all of the `TYPE_IND`s that are **bolded** above are used in PASS, but it's possible the `RESET_BPM_ALL` may have been used without my detecting it.  The associated structures, used as arguments for `%SVC(NM)` are noted above at the far right.  It's possible that the list of structures is incomplete.

Regarding the field `VAR_DATA1`, I think that it may be assigned a bus number, as in [Table 8.2-1 of the _PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf#page=764).

`VAR_DATA2` is TBD.

### `SVC` Type 37 (0x25)

* Purpose: I have no explanation of service type 37 in plain English, but PASS comments imply that it's "USED TO RESTORE BCE ELEMENTS".  A BCE, you'll recall, is a [Bus Control Element](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=439).
* Invocation by HAL/S macro `BCEMOD(NM)`
* Setup by HAL/S macro `BCEMDLST`

Parameter structure `NM`:
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID: 
      1 DFLGSVC INTEGER, /* 37 */
      1 DLRU INTEGER;
</pre>
There are various instances of this structure with differing base-names (_`XXX`_) and values of `DLRU`, all presumably associated with different BCE's:

* `SAF_RESET_SERIAL_PL.DLRU` = 0
* `RESTORE_ALL_PL.DLRU` = 0
* `RESTORE_NSP1_PL.DLRU` = 17
* `RESTORE_NSP2_PL.DLRU` = 18
* `RESTART_MCIU_PL.DLRU` = 19
* `PSP1RESET_PL.DLRU` = 20
* `PSP2RESET_PL.DLRU` = 21
* `PDIRESET_PL.DLRU` = 22
* `RESTORE_NSP1_PL.DLRU` = 31
* `RESTORE_NSP2_PL.DLRU` = 32

You'll notice that BCE's are numbered from 1 through 24, so 0, 31, and 32 are not legal numbers.

### `SVC` Type 38 (0x26)

* Purpose: SYNC MASK MAINTENANCE, according to comments in SYNCMACS.hal
* Invocation by HAL/S macro `SMR(NM)`
* Setup by HAL/S macro `SYNCMASK(NM)`

Parameter structure:  There is no data other than the service code.

### `SVC` Type 39 (0x27)

* Purpose: REDUNDANT SET SYNC, according to comments in RSFSMACS.hal
* Invocation by HAL/S macro `RSFAIL(NM)`
* Setup by HAL/S macro `RSFFS_PARM(NM)`

Parameter structure `NM`:
<pre>
  STRUCTURE RSFFS_STRUCT RIGID DENSE:  
      1  REQ_TYPE BIT(8),    /* 0x70 */
      1  SVC_NUM BIT(8),     /* 39 */
      1  GPC_MASK BIT(16);   /* 0x0000 */
</pre>

### `SVC` Type 40 (0x28)

* Purpose: TBD
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 41 (0x29)

* Purpose: TBD
* Invocation by HAL/S macro `SCHEDIO(NM)`
* Setup by HAL/S macro `SIO` or `CIO`

For `SIO` setups, the parameter structure `NM` is:
<pre>
  STRUCTURE `NM`_PARM RIGID:
      1 DSVCNUM INTEGER,                /* 41 */
      1 DPROCN NAME PROGRAM,
      1 DIOSN NAME <i>XXX</I>_PL-STRUCTURE ;
</pre>
For `CIO` setups, the parameter structure `NM` is:
<pre>
  STRUCTURE `NM`_PARM RIGID:
      1 DSVCNUM  INTEGER,               /* 41 */
      1 DPROCN NAME PROGRAM,
      1 DIOSN    INTEGER;               /* 0 */
</pre>
The two cases can be distinguished in that 0 is not a proper `NAME(...)`, or more accurately, it is the `NULL` `NAME`.

### `SVC` Type 42 (0x2A)

* Purpose: "UPLINK OPS" according to program comments in OPSUPMAC.hal.
* Invocation by HAL/S macro `OPS_SVC(SN)`
* Setup by HAL/S macro `OPS_PL(SN)`

Parameter structure `SN`:
<pre>
  STRUCTURE `SN`_PL RIGID DENSE:                          
      1  REQ_TYPE    BIT(8),   /* REQUEST TYPE */ /* 42 */        
      1  SVC_NUM     BIT(8),   /* SVC NUMBER */   /* 0 */
      1  DWORD1      INTEGER,  /* DATA WORD 1 */          
      1  DWORD2      INTEGER;  /* DATA WORD 2 */
</pre>

### `SVC` Type 43 (0x2B)

Service 43 is a collection of subservices, with the subservice type determined by the MSB of the first halfword of the parameter structure, a field known as `REQ_TYPE`.

#### `REQ_TYPE`=1

* Purpose: TBD
* Invocation by HAL/S macro `MTU_FMT_CONV(SN)`
* Setup by HAL/S macro `MTU_FMT_CONV_PL`

Parameter structure `SN`:
<pre>
  STRUCTURE MTU_FMT_CONV_STR RIGID DENSE:
      1 REQ_TYPE BIT(8),             /* 1 */
      1 SVC_NUM BIT(8),              /* 43 */
      1 MTU_FMT NAME INTEGER,                                             
      1 SD_FMT NAME SCALAR DOUBLE;                                        
</pre>

#### `REQ_TYPE`=2

* Purpose: I don't know in detail what this subservice is for, but program comments (in ASGCYCLI.hal) refer to it as "CONVERT GPC SELF TIME TO DISPLAYABLE FORM".
* Invocation by HAL/S macro `FXFLCVT(SN)`
* Setup by HAL/S macro `FXFLCVT`

Parameter structure `SN`:
<pre>
STRUCTURE FXFL_FMT_CONV_STR RIGID DENSE:
    1 REQ_TYPE BIT(8),             /* 2 */
    1 SVC_NUM BIT(8),              /* 43 */
    1 FX_FMT NAME INTEGER DOUBLE,
    1 FL_FMT NAME SCALAR DOUBLE;
</pre>
A couple of structures of this type are defined in PASS for use in invoking service 43:

* `FXFL_PRMS` (ASGCYCLI.hal `ASG_CYCLIC_UPDATE`).
* `ASL_MET_PL` (ASLTMC.hal `ASL_TM_COORD`)

### `SVC` Type 44 (0x2C)

Services 44, 45, and 46 are interrelated.  None of them have parameter data other than just the service code itself.  While I cannot tell you exactly how they function, here's what I gather:

* There are 5 "annunciation `COMPOOL`s" involved in handling fault messages:
    * SSW &mdash; Systems Software (CDSANNUN.hal)
    * GNC &mdash; Guidance, Navigation, and Control (CDKANNUN.hal)
    * VU &mdash; Vehicle Utility (CDZANNUN.hal)
    * SM &mdash; Systems Management (CDTANNUN.hal)
    * PL &mdash; Payload (CDQANNUN.hal)
* Annunciations somehow enter or leave the `COMPOOL`s via direct memory access (DMA).
* This DMA can be protected against interrupts.
* Services 44, 45, and 46 pertain only to the Payload annunciation `COMPOOL`.
* Service 44 is paired with service 45 to disable and then reenable interrupt protection for the PL `COMPOOL`.
* Service 46 is paired with service 45 to disable and then reenable "non-syncing" interrupt protection for the PL `COMPOOL`.
* None of the three services (44, 45, 46) requires any data beyond just the service number.

In HAL/S, application of these services is typically performed via macros (`REPLACE`), as in:
<pre>
D INCLUDE PROTMACS
  .
  .
  .
C For service 44/45:
  INTRPT_PROT_DO(INT_LABEL); /* INT_LABEL is a new, unique identifier */
  <i>... HAL/S statements ...</i>
  INTRPT_PROT_END(INT_LABEL);
  .
  .
  .
C For service 46/45:
  INTRPT_PROT_NS(<i>... HAL/S statements ...</i>);
</pre>
but ultimately either of these just amounts to:
<pre>
  %SVC(44);  /* or %SVC(46); */
  <i>... HAL/S statements ...</i>
  %SVC(45);
</pre>

### `SVC` Type 45 (0x2D)

See service 44 above.

### `SVC` Type 46 (0x2E)

See service 44 above.

### `SVC` Type 47 (0x2F)

* Purpose:Program comments in PASS file CTRMACS.hal have the following to say about service 47:
<pre>
C * TITLE      -     RESET COUNTER REPLACE MACRO                     *  000300AA
C *                                                                  *  000400AA
C * PURPOSE    -     SETS UP SVC PARAMETER LIST AND ISSUES SVC TO    *  000500AA
C *                  RESET FCOS NORMAL ERROR COUNTERS FOR A GIVEN    *  000600AA
C *                  DEVICE ID                                       *  000700AA
C *                                                                  *  000800AA
C *                  NOTE: CURRENT IMPLEMENTATION DOES NOT ALLOW     *  000900AA
C *                        FOR RESETTING OF DEU OR GSE SPECIAL       *  001000AA
C *                        ERROR COUNTERS                            *  001100AA
</pre>
* Invocation by HAL/S macro `RESET_CTR(SN)`
* Setup by HAL/S macro `RESET_CTR_LST`

Parameter structure `SN`:
<pre>
  STRUCTURE `SN`_PL RIGID:
      1 CTRSVCNO INTEGER,  /* 47 */
      1 CTRDEVID INTEGER;
</pre>

A couple of structures of this type are declared in PASS for use with `%SVC(SN)`:

* `PMUIO` (SPCPPC.hal `SPC_PPCOMM`), with `CTRDEVID` = 10 "PMU DEVICE ID" (according to IOMACS.hal).  The program comments refer to this as "ERROR COUNTER RESET FOR PMU".
* `RESET_NSP_CTR` (AIESIP.hal `SYSTEM_INTERFACE_PROCESSOR`), with `CTRDEVID` = 24 "NSP DEVICE ID" (according to IOMACS.hal).

### `SVC` Type 48 (0x30)

* Purpose: I have no description of service type 48, except that it is included among the "CONFIGURATION MANAGEMENT REQUEST MACROS" in CMRMACS.hal.
* Invocation by HAL/S macro `BFCRUNCO(NM)`
* Setup`NM` is declared as an `INTEGER` variable initialized as 48.  There is no additional data, so no parameter structure is required.

Several PASS files declare such an integer, `BFCCO`, and then run `%SVCO(BFCCO)`, namely

* AIBGPCLO.hal (`GPC_LOCATOR`).  The comments refer to `BFCRUNCO(BFCCO)` as "RESET BFC RUN DISCRETE".
* ARXRSBUS.hal (`REDUNDANT_SET_BUS_CONFIGURATION_CHANGE`).
* ASMAUX.hal (`ASM_AUX_DPS`).  

### `SVC` Type 49 (0x31)

* Purpose: CLEAR THE SOFT ERROR COUNTER, according to comments in SECMACS.hal
* Invocation by HAL/S macro `CLEAR_SEC`
* Setup by HAL/S macro `SEC_CLEAR_LST(SN)`

Parameter structure `SN`:
<pre>
  STRUCTURE `SN`_PL RIGID:
      1 SECSVCNO INTEGER;   /* 49 */
</pre>

### `SVC` Type 52 (0x34)

* Purpose: The HAL/S `DATE` function, according to comments in DATE.asm
* Invocation by AP-101S macro `DATE`

Parameter structure:
<pre>
* First byte:  0x05
* Second byte:  52

</pre>

### `SVC` Type 126 (0x78)

* Purpose: The HAL/S `CLOCKTIME` function, according to comments in CLOCK.asm
* Invocation by AP-101S macro `CLOCK`

Parameter structure, I _think_: 

* First byte:  0x02
* Second byte:  126

</pre>

## SVC Processing By FCOS

There are two FCOS source-code files purporting to handle `SVC` interrupts, namely SVCALT.asm and SVCHNDLR.asm.  The former appears to be a later revision of the latter.  However, these files appear to be interested in logging errors of those `SVC` interrupts rather than actually servicing them.  It's unclear to me yet how the interrupts get serviced.

## `%SVCI` vs `%SVC`

Besides `%SVC(n)`, the Backup Flight Software (BFS) version of the HAL/S compiler &mdash; i.e., **HALSFC** invoked with the command-line switch `--bfs` &mdash; additionally recognizes invocations of the form `%SVCI(n)`.  Indeed, `%SVCI(n)` is _required_ sometimes by the BFS compiler, but is not recognized or supported in any way by the Primary Flight Software (PFS) version of the compiler.  It too translates ultimately to an `SVC` instructions after compilation, but not quite in the same way as `%SVC(n)` would.

The distinction is that:

* `%SVC(n)` compiles to the AP-101S instruction `SVC d(R1)`.  What this means is that the object `n` is supposed to reside in the program's _data section_, whose address is conventionally stored in the CPU's general-register `R1`.  In this scheme, `d` is the numerical displacement into the data section at which object `n` is stored.  So in other words, `d(R1)` is the address of `n` in memory.
* `%SVCI(n)` compiles to the AP-101S instruction `SVC n(R3)`.  This is similar to the above, except that when `R3` is used as the base register (versus `R1` as used above), it is treated by the CPU to mean "don't use any base register".  Or in different words, `n` is essentially treated as an _immediate value_ passed directly to the CPU rather than being used to construct an address.  My guess would be that "SVCI" actually stands for "SVC Immediate".

What "immediate values" can be used with `%SVCI`?  I think that the allowed values and some clue as to their interpretation can be found in this table in BFS's EQU.asm:
<pre>
*        FOLLOWING MNEMONICS FOR 'SVC' LISTING CROSS-REFERENCE          00012700
*  CALL    WD 0 OF PARAMETER LIST/DESCRIPTION                           00012900
QUIT     EQU   X'FFFF'        RETURN TO DISPATCHER & DETACH SELF.       00013100
*                             NO PARAMETER LIST                         00013200
NEXT     EQU   0              RETURN TO DISPATCHER. NO PARAMETER LIST   00013400
RESTART  EQU   X'000F'        SOFTWARE RESTART                          00013600
SUBLIBER EQU   X'0014'        HAL/S SUBROUTINE LIBRARY ERROR RECOVERY   00013800
APIO     EQU   X'0015'        APERIODIC I/O REQUEST                     00014000
ATTACH   EQU   X'0016'        INSERT MODULE IN SCHEDULE &/OR SET        00014200
*                             INITIAL ENTRY (CARRY=1)                   00014300
DETACH   EQU   X'0017'        REMOVE MODULE FROM SCHEDULE               00014500
STOP     EQU   X'0018'        HALT MODULE & DETACH                      00014700
</pre>

In practice, every invocation of `%SVCI` in the surviving BFS source code is either `%SVCI(NEXT)` or `%SVCI(QUIT)`.  These `%SVCI(n)` invocations appear the end of a `PROGRAM`.  In BFS, execution is organized into chains in which one `PROGRAM` after another is executed in sequence.  I believe that `%SVCI(NEXT)` informs the operating system either that chaining is being done to the next `PROGRAM` in the sequence, whereas `%SVCI(QUIT)` informs it that the chain has come to an end.

In HAL/S test programs here at Virtual AGC that are intended to be compilable with both the PFS and BFS forms of the HAL/S compiler, we'll typically end these programs with a line that looks like:
<pre>
Y %SVCI(0);
</pre> 
This is a form of [conditional compilation (CARDTYPE)](https://www.ibiblio.org/apollo/HAL.html#cardtype), in which the `Y` in column 1 is automatically turned into a `C` (full-line comment) for the PFS form of the compiler, but to a blank for the BFS form of the compiler.

> **Aside**:  You may observe that it would have been more logical to use `%SVCI(-1)` above.  You are correct, but the HAL/S compiler technically requires an integer literal or a variable as the parameter for `%SVCI(n)`.  But as you may recall `-1` is not a literal integer in HAL/S, but rather is an arithmetical expression in which the operator `-` acts on the literal number `1`. So `%SVCI(-1)` is a syntactical error in HAL/S.  With no underlying BOS to interpret any of it anyway, I just went with `%SVCI(0)`.

It may happen that people are confused when seeing this into thinking that perhaps they should end their own source code with `%SVC(0)`.  They should _not_ do so.

Some additional explanation can be [found here](https://www.ibiblio.org/apollo/HAL.html#dangers).

## `%SVC` Usage in BFS

We have only small fragments of Backup Flight Software (BFS) source code, so we can't really gather a complete list of supervisor calls.  Recognize too that the underlying operating system differed in BFS vs PASS, namely the Backup Operating System (BOS) for the one and the Flight Control Operating System (FCOS) for the other, so there's no _a priori_ reason to think there's much or any correspondence between their supervisor calls.

In BFS HAL/S source code we have, all `%SVC(n)` invocations can be found in one of two modules, namely `ABT_CNTL` ("ABORT CONTROL SEQUENCE") and `BEC` ("BACKUP EVENTS CONTROLLER"):

* `%SVC('ATTACH OMS_RCS_XFD');`
* `%SVC('ATTACH OPS_1_SEQ_AC');`
* `%SVC('ATTACH OPS_3_SEQ_AC');`
* `%SVC('DETACH OPS_1_SEQ_AC');`
* `%SVC('DETACH OPS_1_SEQ_AC, ME_HIP_IN');`
* `%SVC('ATTACH OPS_3_SEQ_AC, SYS_INIT');`
* `%SVC('DETACH ABT_CNTL');`
* `%SVC('DETACH ME_HIP_IN');`

These statements are interesting, in that what is passed as an argument to `%SVC(n)` is a literal character string rather than a number.  

Also interestingly, though purely of academic interest, the [_HAL/S-FC User's Manual_](https://www.ibiblio.org/apollo/Shuttle/HAL_S-FC%20User's%20Manual%20Nov%202005.pdf#page=91) states the following:

> <img width="610" height="220" alt="Screenshot at 2026-06-01 22-53-55" src="https://github.com/user-attachments/assets/1a755d63-3aa6-46fd-9965-c0a3a7d73a1e" />

However, that document is quite PASS-centric, so it's unclear how seriously we should apply its comments to BFS.  In fact, `%SVC('...')` statements with literal strings do fail to compile in the PASS/PFS version of the HAL/S compiler, though compilation with `n` as a `CHARACTER` variable does succeed.

But theoretical points about PASS/PFS aside, in the expression `%SVC(n)`, `n` is actually a _pointer_ to the particular character string, which is encoded in memory as:

* First byte:  Maximum allocated length for the string (0-255).
* Second byte:  Current number of characters in the string.
* Third byte and beyond:  The actual characters of the string, encoded in the DEU character set.

What's going on here is speculation, but I think that it relates to the discussion of `%SVCI(n)` in the preceding section.  I think that the interrupt-service routine in BOS that is triggered by `%SVC(n)` is capable of interpreting strings like these, and that the action it takes is:

* For 'ATTACH _program_' it appends the `PROGRAM` named '_program_' to the end of the execution chain.
* For 'DETACH _program_' it removes the next occurrence of the `PROGRAM` named '_program_' from the execution chain.

Both `ABT_CNTL` and `BEC` themselves end with `%SVCI(NEXT)`, so it's easy to imagine them being run with an depleted execution chain, setting up the execution chain with some desired sequence of `PROGRAM`'s, and finally ending with `%SVCI(NEXT)` to proceed to the beginning of the now-full execution chain.

> **Aside**:  You may wonder how the actual interrupt-service routine that's triggered when the `SVC` instruction is eventually executed knows how to distinguish between `%SVC` (which passes an address to `SVC`) and `%SVCI` (which passes an immediate number to `SVC`).  The answer is that I don't know for sure, but I feel pretty confident that neither 0 (`NEXT`) nor -1 (`QUIT`) is going to be a memory address at which a string can reside, so it may be just as simple as range-checking the operand.
