## Contents

* [Introduction](#introduction)
* [How Complete Is This Wiki Page?](#how-complete-is-this-wiki-page)
* [References](#references)
* [`%SVC` PASS How-To](#svc-pass-how-to)
* [Understanding Parameter Structures](#understanding-parameter-structures)
* [`%SVC` Usage in PASS](#svc-usage-in-pass)
    * [`SVC 0`](#svc-0)
    * [`SVC` Type 0 (0x00)](#svc-type-0-0x00)
    * [`SVC` Types 1 (0x01) Through 15 (0x0F)](#svc-types-1-0x01-through-15-0x0F)
    * [`SVC` Type 19 (0x13)](#svc-type-19-0x13)
    * [`SVC` Types 20 (0x14) Through 23](#svc-types-20-0x14-through-23-0x17)
    * [`SVC` Type 24 (0x18)](#svc-type-24-0x18)
    * [`SVC` Type 25 (0x19)](#svc-type-25-0x19)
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
* [`%SVCI` vs `%SVC`](#svci-vs-svc)
* [`%SVC` Usage in BFS](#svc-usage-in-bfs)

## Introduction

This wiki page is about interfacing HAL/S software running on the AP-101S General Purpose Computers (GPC) to peripheral devices within the Space Shuttle, presumably in an emulated way.

But I began writing this wiki page convinced that not enough contemporary documentation about the HAL/S `%SVC` macro and the related AP-101S instruction `SVC` was available for creating AP-101S emulators suitable for use with Space Shuttle flight software ... which includes creation of simulated peripheral devices interfacing to emulated AP-101S emulators, like those needed for use in spacecraft simulators like Orbiter.  My initial belief has turned out to be somewhat mistaken, and a number of very rich sources of such information have been pointed out to me (thanks Don Schmidt!) in the interim, as well as a few I've discovered on my own.  Therefore my emphasis on this page has necessarily evolved from one of reverse-engineering Space Shuttle flight software to one of harvesting the existing documentation, and merely filling in whatever gaps I perceive in it.

There are a couple of basic points to begin with.

First, in general, an `%SVC(n)` invocation in HAL/S compiles essentially directly to an invocation of the AP-101S instruction `SVC`.  Basically, what this "supervisor call" instruction does is to trigger an interrupt, and what the interrupt service routine is supposed to do when that happens is the part we try to understand here.

Second, the supervisor calls are not the only things you need to understand in order to execute general-purpose HAL/S programs (as distinguished from HAL/S programs embedded in a Space Shuttle's data processing system). In particular, if you were to write or work with HAL/S program such as those found in [Michael Ryer's book _Programming in HAL/S_](https://www.ibiblio.org/apollo/Shuttle/Programming%20in%20HAL_S%20Sept%201978.pdf), you need your software to interact with keyboards, printers, computer display, and files, not with Space Shuttle display units.  These involve HAL/S statements such as "`READ(5) ...;`" and "`WRITE(6) ...`", as in
<pre>
  WRITE(6) 'The number is ' || 4;
</pre>
Such HAL/S statements _do not_ compile to AP-101S `SVC` instructions, because a Space Shuttle has no general-purpose keyboard, printers, or display.  Rather, an entirely separate interface mechanism is used.  _Why_ is there a separate mechanism?  Well, reverse the question, and ask why they'd bother to implement stuff in Space Shuttle software to support equipment that no Space Shuttle actually had?  It's a basic tenet of high-reliability software development _not_ to include unnecessary functionality.  (Not that that fundamental principle stopped the PASS software developers from doing so in lots of other ways.)

At any rate, I will not cover the non-`SVC`-based interface between HAL/S and the world here, because everyone I know of who is involved in AP-101S emulation is aware of it already, and I can only parrot what those folks already know, which would be silly and presumptuous of me.  [Refer instead to the notes Don Schmidt has provided as program comments for his AP-101S emulator](https://github.com/ColanderCombo/nsts-sim-gpc/blob/d1cc6e01b38946a04bd801680685926a32439e1c/gpc/halUCP.coffee). 

## How Complete Is This Wiki Page?

To date, I have tried merely to map all of the services provided by the PFS (Primary Flight Software) to FCOS (Flight Computer Operating System) interface, describing the parameter structures used to excange data between the two, both in formal HAL/s form and in raw-memory form.  That effort is relatively complete, with a few gaps I have so far been unable to close.

Where this effort has fallen short, is that while I can tell you (for example) what data is exchanged between PFS and FCOS in order to overlay a section of memory, I cannot tell you exactly what "overlaying memory" means with any specifics, and the "data" is identified only as a set of names and datatypes of variables.  It would be far preferable to have a fully worked example, in which each variable and the action of the service were explained.  For some services, this would be relatively easy; for some, like Overlay Memory, it's harder.  I think.

So there's much work to be done to fully flesh out this wiki page, if anything close to usable documentation is to result.  I don't foresee actually doing that fleshing-out myself, because I have lots of other things to do.

The contemporary documentation listed in the next section, and other documentation not yet listed, can hopefully fill in some of these gaps ... should anyone care to wade into it in a determined manner.

Unfortunately, much of the information already on this page comes from tracing through PASS source code, which unfortunately remains privileged at this time, so I can't pretend or even wish that someone else can do it for me ... which means that it likely will have to remain undone for the foreseeable future.

## References

* [_Space Shuttle Model AP-101S Principles of Operation_](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=200) (documents the `SVC` instruction).
* [_HAL/S Programming Course_](https://www.ibiblio.org/apollo/Shuttle/Courses/Basic%20HAL-S%20Programming%20Course/CourseSlides.pdf).
* [_HAL/S-FC User's Manual_](https://www.ibiblio.org/apollo/Shuttle/HAL_S-FC%20User's%20Manual%20Nov%202005.pdf).
* [_HAL/S Programmer's Guide_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf).
* [_PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf).
* [_Space Shuttle Orbiter Avionics Software Interface Control Document: HAL/FCOS_, Revision 5](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf). (I'll call this just FCOS ICD.)
* [_Space Shuttle Orbiter Avionics Software Approach and Landing Test (ALT) System Software Design Specification_](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf).
* [_Data Processing System (DPS) Console Handbook_, basic revision F](https://www.ibiblio.org/apollo/Shuttle/DPS%20Console%20Handbook.pdf)

## `%SVC` PASS How-To

Here's how `%SVC` works in PASS. For BFS, you should instead see the section ["`%SVC` Usage in BFS"](#svc-usage-in-bfs) below.

A HAL/S statement like `%SVC(n)` is processed by the compiler like this:

* `n` represents a structure in which the least-significant byte (LSB) of the first halfword is a code indicating the type of service requested, and the other fields of the structure provide the parameters for processing that service.  
* The compiler's AP-101S code-generator emits a `SVC` instruction whose operand is a pointer to the structure `n` described above.

> **Note**: It occasionally happens in PASS/PFS that in `%SVC(n)`, `n` is simply an integer literal representing the `SVC` type.  `SVC` types are all numbers in the range 0-255, and any such literal would be processed by the HAL/S compiler by storing it in memory (as a 16-bit `INTEGER`), and presenting its _address_ as the actual argument to `%SVC(...)`.  Thus at the AP-101S assembly-language level of the `SVC` instruction, it still corresponds to the description given above where `n` is a structure ... but a structure containing a single halfword field.  In other words, using just an integer literal for `n` could be appropriate if the service required no additional data beyond the service type.

> **Note**: Some `SVC` types provide multiple subservices specified by the MSB of the first halfword or by additional fields in the parameter structure.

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

Thus:  The interrupt-service routine triggered by `%SVC(CDIV_DATA_WRT)` would be expected to:

1. Follow the address it's given as an operand to find the actual parameter structure.
2. Looking at the LSB of the first halfword of the parameter structure, see which particular service type is requested.
3. In some cases, look at other structure fields to determine a specific subservice type requested.
4. Knowing what type of parameter structure is used for each service/subservice type, it should do whatever's required based on the parameters in the fields of that structure. 

## Understanding Parameter Structures

> **Note**:  In this section I'll be talking about some things which are implementation-specific, even though the documentation I refer to may not be fully implementation-specific.  To be clear, when I say "HAL/S" in this section, I mean specifically the Intermetrics implementation of the HAL/S compiler for the AP-101 CPU.

On this wiki page, we'll sometimes be able to specify the parameter structures in terms of actual AP-101S memory, but in other cases we'll have to describe them in HAL/S terms.  To use those HAL/S-based descriptions, it's necessary to understand how HAL/S `STRUCTURE`s map to AP-101S memory.  In my explanations, I'll assume that the emulator models AP-101S "memory" as an array of 8-bit bytes.  Depending on the computer language in which an AP-101S emulator may be written, of course, it may be possible for the memory to be modeled in other ways; in C, for example, it would be possible to model memory as an array of `uint16_t` 16-bit "words", which would in fact be more authentic.  If you have done so, you'll need to adapt the byte-based explanation given here to match the memory model used in your emulator.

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

Lacking convenient FCOS or PASS documentation to describe many of the `SVC` types and their associated parameter arrays, it falls to us in this section to perform an inventory of all PASS source code, for every `SVC` type that would need to be implemented for an emulator to have full functionality.  That's what we do in the subsections below.

### `SVC 0`

`SVC 0` (not service _type_ 0) stores the value of the Program Status Word (PSW) in a global doubleword variable `SVCO` (that's the letter O, not the digit 0).

### `SVC` Type 0 (0x00)

There is no `SVC` type 0.

### `SVC` Types 1 (0x01) Through 18 (0x12)

These service types are covered well in the FCOS ICD and I don't have anything usefule to add to it, so refer directly to the ICD sections mentioned below:

1. (0x01) Services the HAL/S real-time-control statement "`SCHEDULE`": Initializes a process for execution.  Refer to [FCOS ICD section 4.2.1.1](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=6)
2. (0x02) Services the HAL/S real-time-control statement "`TERMINATE`": Immediately terminates the current process. Refer to [FCOS ICD section 4.2.1.2](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=8).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=83).
3. (0x03) Services the HAL/S real-time-control statement "<code>TERMINATE <i>label</i></code>": Immediately terminates the specified process.  Refer to [FCOS ICD section 4.2.1.2](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=8).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=83).
4. (0x04) Services the HAL/S real-time-control statement "`CANCEL`": Terminate the current process after its current cycle is complete. Refer to [FCOS ICD section 4.2.1.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=8).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=91).
5. (0x05) Services the HAL/S real-time-control statement "<code>CANCEL <i>label</i></code>": Terminate the specified process after its current cycle is complete. Refer to [FCOS ICD section 4.2.1.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=8).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=91).
6. (0x06) Services the HAL/S real-time-control statement "<code>WAIT <i>&Delta;t</i></code>": Wait for a specified period of time to elapse. Refer to [FCOS ICD section 4.2.1.4](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=9)
7. (0x07) Services the HAL/S real-time-control statement "`WAIT UNTIL`": Wait until an absolute time. Refer to [FCOS ICD section 4.2.1.4](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=9)
8. (0x08) Services the HAL/S real-time-control statement "<code>WAIT <i>event_expression</i></code>": Wait until the specified event expression is true.  Refer to [FCOS ICD section 4.2.1.4](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=9)
9. (0x09) Services the HAL/S real-time-control statement "`WAIT DEPENDENT`".  (Not actually supported.)  Refer to [FCOS ICD section 4.2.1.4](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=9)
10. (0x0A) Services the HAL/S real-time-control statement "`UPDATE PRIORITY`".  (Not actually supported.) Refer to [FCOS ICD section 4.2.1.5](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=9)
11. (0x0B) Services the HAL/S real-time-control statement "<code>UPDATE PRIORITY <i>label</i></code>".  (Not actually supported.) Refer to [FCOS ICD section 4.2.1.5](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=9)
12. (0x0C) Services the HAL/S real-time-control statement "`SIGNAL`": Modify an event variable.  Refer to [FCOS ICD section 4.2.1.6](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=10) (not marked)
13. (0x0D) Services the HAL/S real-time-control statement "`SET`": Set an event variable to TRUE.  Refer to [FCOS ICD section 4.2.1.6](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=10) (not marked)
14. (0x0E) Services the HAL/S real-time-control statement "`RESET`": Set an event variable to FALSE.  Refer to [FCOS ICD section 4.2.1.6](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=10) (not marked)
15. (0x0F) Reserves an `EXCLUSIVE` `PROCEDURE` or `FUNCTION` for use by the current process.  Refer to [FCOS ICD section 4.2.2.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=13).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=63).
16. (0x10) Reserves a data area for use by the current process.  Refer to [FCOS ICD section 4.2.2.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=13).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=63).
17. (0x11) Releases a previously-reserved `EXCLUSIVE` `PROCEDURE` or `FUNCTION`.  Refer to [FCOS ICD section 4.2.2.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=13).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=69).
18. (0x12) Releases a previously-reserved data area.  Refer to [FCOS ICD section 4.2.2.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=13).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=69).

### `SVC` Type 19 (0x13)

* Purpose: Overlay memory.  I think this is something which is used for transitioning from one PASS OPS to another, and the software configuration in AP-101S main memory is replaced by a different configuration.
* Invocation by HAL/S macro `OVERLAY(NM)`
* Setup by HAL/S macro `OVLYLST`

Parameter structure `NM`:
<pre>
  STRUCTURE <i>XXX</i>_OVLY RIGID:                                    
      1 OVSRCE INTEGER,    /* 19 or 19+256 */
      1 OVCASE INTEGER,    /* 1=OVLYMEM, 2=OVLYINT, 3=OVLYRTV, 4=OVLYSTR
      1 OVOPSOV INTEGER,                                       
      1 OVEVENT NAME EVENT LATCHED,                             
      1 OVSTAT NAME BIT(16);                           
</pre>

Here's what's known or guessed about the various parameters:

* `OVSRCE`:  The data source:
    * 19 = Mass Memory Unit (MMU).
    * 19+256 = General Purpose Computer (GPC).
* `OVCASE`:  The desired action:
    * `OVLYINT`:  Initialize the overlay process?
    * `OVLYRTV`:  Retrieve the memory image of the desired software configuration from the Mass Memory Unit (MMU) and store it in upper memory?
    * `OVLYMEM`:  Copy the memory image from upper memory to lower memory?
    * `OVLYSTR`:  Copy the memory image from lower memory to upper memory
* `OVOPSOV`:  TBD
* `OVEVENT`:  TBD
* `OVSTAT`:  TBD

### `SVC` Types 20 (0x14) Through 23 (0x17)

These service types are covered well in the FCOS ICD and I don't have anything useful to add to it, so refer directly to the ICD sections mentioned below:

20. Services the HAL/S statement "`SEND ERROR`": Passes an error to FCOS for processing in accorance with the `ON ERROR` statement in effect.  Refer to [FCOS ICD section 4.2.3.3](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=20)
21. Services the HAL/S statement "`CLOSE`": Ends an execution cycle of a process.  Refer to [FCOS ICD section 4.2.1.7](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=10)
22. Services the HAL/S functions "`RUNTIME`", "`CLOCKTIME`", "`DATE`", and "`MET`".  Refer to [FCOS ICD section 4.2.4.1](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=25).  Some additional information [can be found here](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=169).
23. Services the HAL/S functions "`PRIO`" (not implemented), "`ERRGRP`", and "`ERRNUM`".  Refer to [FCOS ICD section 4.2.4.2](https://www.ibiblio.org/apollo/Shuttle/IBM-76-SS-1110%20-%20Revision%205%20-%20Space%20Shuttle%20Orbiter%20Avionics%20Software%20-%20Interface%20Control%20Document%20-%20HAL,%20FCOS.pdf#page=25)

### `SVC` Type 24 (0x18)

* Purpose: Service 24 performs I/O, which means that it exchanges data with various devices networked to the computer.  For a reasonably-simple explanation of the network, I'd recommend [section 2.2 of _Data Processing System Workbook_](https://www.ibiblio.org/apollo/Shuttle/DPS%20Workbook.pdf#page=25), though I admit that I don't myself see quite yet how to relate it in detail to service 24.
* Invocation is by HAL/S macro `DIO(SN)`
* Setup by numerous HAL/S macros, which for space considerations I decline to list

Parameter structure `SN` is of the basic form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:                               
      <b>1 DSVCNO INTEGER,               /* I/O SVC number = 24 */</b>       
      1 DUNUSED BIT(3),               /* Unused, all 0's */   
      1 DNOCS BIT(1),                 /* 1 = no checksum, 0 = checksum */
      1 DRTMI BIT(1),                 /* 1 = remote-read transaction, 0 = not remote read */
      1 DSYNT BIT(1),                 /* 1 = SYNC type CS (common set), 0 = RS (redundant set) */
      1 DCOMF BIT(1),                 /* 1 = COMFAULT status needed, 0 = not needed */
      1 DICCR BIT(1),                 /* 1 = Intercomputer Communication (ICC) type request, 0 = not ICC request */     
      1 DTTAG BIT(1),                 /* 1 = time tag requested, 0 = not requested */             
      1 DWAIT BIT(1),                 /* 1 = wait for i/o complete, 0 = don't wait */                 
      1 DPRTR BIT(1),                 /* 1 = i/o transaction protected, 0 = not protected */ 
      1 DSTRQ BIT(1),                 /* 1 = error status requested, 0 = not requested */         
      1 DOTTY BIT(1),                 /* 1 = output operation, 0 = not output operation */
      1 DMFID BIT(3),                 /* Major function ID: 1 = Payload, 2 = GNC, 3 = Systems Management (SM) */
      <b>1 DDEV INTEGER,                 /* DEVICE ID */</b>            
      <b>1 DOPCODE INTEGER,              /* OP CODE */</b>              
      1 DPRIO INTEGER,                /* I/O-transaction priority */         
      1 DWDCT INTEGER,                /* Word count */           
      <i>... sometimes a few additional fields ...</i>
</pre>
However, the service is very complex in that it is actually a collection of a diverse set of related subservices that are selected by parameter-structure fields **`DDEV`** and **`DOPCODE`**.  

Fortunately, [Table 8.2-7 of the _PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf#page=771) is a list of the various device numbers and the operations that apply to them.  By my count, Table 8.2-7 lists some 188 different subservices provided by service 24, though it's probable that they can mostly be implemented in a very regular scheme.  For example, in that table, we find that `DDEV`=2 `DOPCODE`=1 is a GPC-to-GPC "WRT" operation (presumably meaning "write") and `DOPCODE`=2 is a GPC-to-GPC Receive Data Short (RDS) operation.

As you will have noticed above, however, not all of the subservices have identical parameter structures, in that while the block of fields from `DSVCNO` through `DWDCT` is always present &mdash; more-or-less; we'll come to that in a moment&mdash;, there can be "a few additional fields" following that block.  One thing that Table 8.2-7 does _not_ cover is what those additional fields are.  Hopefully the following pepped-up form of Table 8.7-7 will help to fill that gap a bit.  In it, in order to save some space on the page, I've categorized all of the possible forms of the parameter structure by assigning them multi-letter codes, sometimes parameterized, and then listing those codes in the table, in **boldface**.  (If no code is listed in the table, that means the parameter structure is yet to be categorized.)

First letter of the code:

* "A": Just the standard fields listed above.
* "B": "A" but with `DNOCS` field unused and merged into `DUNUSED BIT(4)` field
* "C": "A" but with _both_ the `DNOCS` and `DRTME` fields unused and merged into `DUNUSED BIT(5)` field

The second letter of the code, and the extra fields added (if any):

* "J":
    * `1 DLOC INTEGER             /* BUFFER NAME */`
    * `1 DEVNT INTEGER            /* EVENT */`
* "K":
    * `1 DLOC INTEGER             /* BUFFER NAME */`
    * `1 DEVNT NAME EVENT LATCHED /* EVENT */`
* "L(_ATRB_)":
    * <code>1 DLOC NAME <i>ATRB</i>   /\* BUFFER NAME \*/ </code>
    * `1 DEVNT NAME EVENT LATCHED /* EVENT */`
* "M(_ATRB_)":
    * <code>1 DLOC NAME <i>ATRB</i>   /\* BUFFER NAME \*/ </code>
    * `1 DEVNT INTEGER /* EVENT */`
* "N":
    * `1 DMIA    INTEGER  /* 5-bit MIA (Multiplexer Interface Adapter) address ... maybe! */ `
    * `1 DEVNT NAME EVENT LATCHED`
    * `1 DBMASK  NAME BIT(32)`

> **Note**:  The _ATRB_ mentioned above could be basically any attributes appearing in a HAL/S `DECLARE` statement, such as `SCALAR`, `BIT(8)`, `MYSTRUCT-STRUCTURE`, `INTEGER DOUBLE`, and so on, with some exceptions that I hope needn't concern us.  When a user-defined `STRUCTURE` like `MYSTRUCT-STRUCTURE` is used, it's defined _below_ the table.

> **Aside**:  There's a distinction between `DEVNT INTEGER` and `DEVNT NAME EVENT LATCHED` in HAL/S, though probably not at the assembly-language level.  However, I've chosen here to slavishly copy the HAL/S `STRUCTURE` definitions here, and let fine distinctions like that up to the implementers.

The third letter of the code, and the extra fields added (if any):

* "S": `1 DDCNT INTEGER`
* "T": `1 DBLOCK INTEGER`
* "U": `1 DDMASK BIT(16)`
* "V": `1 DUNUSED2 INTEGER`
* "W": `1 DRAMADR INTEGER /* RAM ADDRESS */`
* "X": `1 DPARNT NAME BIT(32) /* ADDRESS OF PARENT */`
* "Y(_ATRB_)": <code>1 DCWLOC NAME <i>ATRB</i></code>

For example, the code "CL(INTEGER)S" would be interpreted as:
<pre>
C "C":
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:                               
      1 DSVCNO INTEGER,       
      1 DUNUSED BIT(5),        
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
C "L(INTEGER)":
      1 DLOC NAME INTEGER,      
      1 DEVNT NAME EVENT LATCHED, 
C "S":
      1 DDCNT INTEGER;
</pre>

**Note**:  Any given subservice may have _multiple_ acceptable parameter structures associated with it.  What's up with that?  It reflects the fact that there are sometimes formal differences in HAL/S which are in fact no differences at all in the FCOS code servicing the `SVC` interrupt.  For example, from the standpoint of FCOS, there's no difference whatsoever between the HAL/S datatypes `INTEGER` and `BIT(16)`, or between the HAL/S datatypes `BIT(24)` and `BIT(32)`.  For that matter, from FCOS's point of view, there's no difference between `INTEGER` and a `STRUCTURE RIGID` whose first field is an `INTEGER`; true, there may be additional fields in the structure, but if `INTEGER` is an acceptable type to the `SVC` service routine, obviously those other fields in the `STRUCTURE` don't affect anything the `SVC` service routine is doing.  For the most part, in the table below I just list all of the different variations of parameter structures I've found, but in one troublesome case there are so many possibilities, and that identical listing would appear in so many cells of the table, that listing all of them just becomes a ridiculous exercise in foolish consistency.  For that troublesome case, I use the abbreviation **TCS**, which stands for:

>**BL(`INTEGER`)Y(`BIT(24)`)**<br>
**BL(`INTEGER`)Y(`BIT(32)`)**<br>
**BL(`BIT(16)`)Y(`BIT(24)`)**<br>
**BL(`BIT(16)`)Y(`BIT(32)`)**<br>
**BL(`CVBV_BTU_IO-STRUCTURE`)Y(`BIT(24)`)**


Admittedly, this "3-letter" categorization scheme may seem overly complex in its own right rather than being any kind of simplification ... but I hope that if you had seen the monstrous original version of the entry for service type 24, with hundreds of very-similar structures written out in full, you'd appreciate the simplification this representation offers.  At any rate, that remains my dream.

> **Note**: I realized a bit too late in the process of creating the table that GitHub enforces a style on wiki pages that crams tables into narrow band, even if you have a very wide screen, instead surrounding the table with huge left and right margins.  The upshot is that the table below will be too wide to fit in the space provided, and so there will be a horizontal scroll bar at the bottom.  Ouch!  One workaround, if you have a supported browser, is to install a browser extension like [Wide GitHub](https://github.com/xthexder/wide-github) or similar alternatives that relax this GitHub stylistic constraint.  Obviously, it's a bit much to suggest that anybody install a browser extension just to view my table below &#128522;, but the extension exists if you want it.  I installed it myself, from the Chrome Web Store, which was simplicity myself, and it worked like a charm for me.

> **Note**: The table below is incomplete almost by its very nature.  However, a handful of subservices stand out by virtue of the fact that I have been unable to find any use of them in PASS source code, and hence have been unable to deduce their parameter structures.  The comments for [service type 40 below](#svc-type-40-0x28) present a theory as to why that may be the case.

Without further ado, here's the improved table: 
<br>

|`DDEV`                                                                                                                                                                                         |`DOPCODE` = 1                                                                                         |`DOPCODE` = 2                                              |`DOPCODE` = 3                                                                                                                                                                                                                                                                    |`DOPCODE` = 4                                                                                                 |`DOPCODE` = 5                                                                     |`DOPCODE` = 6                                                                     |`DOPCODE` = 7                                 |`DOPCODE` = 8                                     |`DOPCODE` = 9                                               |`DOPCODE` = 10                                                               |`DOPCODE` = 11|`DOPCODE` = 12|`DOPCODE` = 13|
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------|--------------------------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------------|--------------|--------------|--------------|
|1 IPR via ICC (RS)<br>[See here](https://www.ibiblio.org/apollo/Shuttle/JSC-12770,%20Vol.5%20-%20Shuttle%20Flight%20Operations%20Manual,%20Data%20Processing%20System%20(1978-11).pdf#page=125)|                                                                                                      |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|2 GPC to GPC                                                                                                                                                                                   |WRT                                                                                                   |RDS                                                        |No-op                                                                                                                                                                                                                                                                            |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|3 SSIP ICC                                                                                                                                                                                     |                                                                                                      |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|4 SSUS output                                                                                                                                                                                  |**CL(`INTEGER`)Y(`BIT(24)`)**<br>**CL(`BIT(16)`)Y(`BIT(24)`)**<br>**CL(`BIT(16)`)Y(`BIT(32)`)**<br>WRT|                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|5 DEU #1                                                                                                                                                                                       | **CL(`BIT(16)`)**<br>Fill                                                                            | **CL(`INTEGER`)**<br>Poll                                 | **CL(`BIT(16)`)**<br>IPL Fill                                                                                                                                                                                                                                                   | **CL(`INTEGER`)**<br>Dump                                                                                    | **CL(`BIT(16)`)**<br>Request BITE status                                         | **CL(`INTEGER`)**<br>Reset scratch pad line                                      | **CL(`BIT(16)`)**<br>Critical format fill    | **CL(`DM4V_BKGD_BUF-STRUCTURE`)**<br>Remote fill | **CL(`VMM_NAME1-STRUCTURE`)**<br>Remote dump               | **CL(`BIT(16)`)**<br>MEDS transfer                                          |
|6 DEU #2                                                                                                                                                                                       | **CL(`BIT(16)`)**<br>Fill                                                                            | **CL(`INTEGER`)**<br>Poll                                 | **CL(`BIT(16)`)**<br>IPL Fill                                                                                                                                                                                                                                                   | **CL(`INTEGER`)**<br>Dump                                                                                    | **CL(`BIT(16)`)**<br>Request BITE status                                         | **CL(`INTEGER`)**<br>Reset scratch pad line                                      | **CL(`BIT(16)`)**<br>Critical format fill    | **CL(`DM4V_BKGD_BUF-STRUCTURE`)**<br>Remote fill | **CL(`VMM_NAME1-STRUCTURE`)**<br>Remote dump               | **CL(`BIT(16)`)**<br>MEDS transfer                                          |
|7 DEU #3                                                                                                                                                                                       | **CL(`BIT(16)`)**<br>Fill                                                                            | **CL(`INTEGER`)**<br>Poll                                 | **CL(`BIT(16)`)**<br>IPL Fill                                                                                                                                                                                                                                                   | **CL(`INTEGER`)**<br>Dump                                                                                    | **CL(`BIT(16)`)**<br>Request BITE status                                         | **CL(`INTEGER`)**<br>Reset scratch pad line                                      | **CL(`BIT(16)`)**<br>Critical format fill    | **CL(`DM4V_BKGD_BUF-STRUCTURE`)**<br>Remote fill | **CL(`VMM_NAME1-STRUCTURE`)**<br>Remote dump               | **CL(`BIT(16)`)**<br>MEDS transfer                                          |
|8 DEU #4                                                                                                                                                                                       | **CL(`BIT(16)`)**<br>Fill                                                                            | **CL(`INTEGER`)**<br>Poll                                 | **CL(`BIT(16)`)**<br>IPL Fill                                                                                                                                                                                                                                                   | **CL(`INTEGER`)**<br>Dump                                                                                    | **CL(`BIT(16)`)**<br>Request BITE status                                         | **CL(`INTEGER`)**<br>Reset scratch pad line                                      | **CL(`BIT(16)`)**<br>Critical format fill    | **CL(`DM4V_BKGD_BUF-STRUCTURE`)**<br>Remote fill | **CL(`VMM_NAME1-STRUCTURE`)**<br>Remote dump               | **CL(`BIT(16)`)**<br>MEDS transfer                                          |
|9 DDU                                                                                                                                                                                          |**CL(`INTEGER`)**<br>WRT all DDU                                                                      |**CL(`INTEGER`)**<br>WRT ADI                               |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|10 PMUs                                                                                                                                                                                        |WRT GPC Data RAM                                                                                      |**BL(`SFL_ZCON-STRUCTURE`)W**<br>WRT 128 KBPS Program      |**BL(`SFL_ZCON-STRUCTURE`)W**<br>WRT 64 KBPS Program                                                                                                                                                                                                                             |**BM(`SFL_ZCON-STRUCTURE`)W**RDS 128 KBPS Program                                                             |**BL(`SFL_ZCON-STRUCTURE`)W**<br>RDS 64 KBPS Program                              |**CL(`BIT(16)`)**<br>**CL(`CVBV_BTU-STRUCTURE`)**<br>**CL(`INTEGER`)**<br>RDS BITE|**CL(TBD)**<br>Hard FMT select                |**CL(`INTEGER`)**<br>Program FMT<select           |SM RDS OI/PL RAM                                            |**CL(`INTEGER`)Y(`BIT(32)`)**<br>TCS RDS OI/PL RAM                           |**CL(`INTEGER`)W**<br>WRT 64 KBPS 1 word      |**CL(TBD)Y(TBD)**<br>TCS RDS 64/128 KBPS PGM              |
|11 MMU                                                                                                                                                                                         |**BL(`SCALAR`)T**<br>WRT with checksum                                                                |**BL(TBD)T**<br>WRT without checksum                       |**BL(`SCALAR`)T**<br>**BL(`INTEGER`)T**<br>**BL(`VMM_NAME2-STRUCTURE`)T**<br>**BL(`VMM_NAME3-STRUCTURE`)T**<br>**BL(`SFL_ZCON-STRUCTURE`)T**<br>**BL(`SRE_NAME1-STRUCTURE`)T**<br>**BL(`AIGV_MM_BUFFER_NAME-STRUCTURE`)T**<br>**BL(`DXRV_ZCON-STRUCTURE`)T**<br>RDS with checksum|**BL(`INTEGER`)T**<br>**BL(`VMM_NAME3-STRUCTURE`)T**<br>**BL(`PGM_NAME1-STRUCTURE`)T**<br>RDS without checksum|**BL(`VMM_NAME1-STRUCTURE`)T**<br>**BL(`SCK_NAME1-STRUCTURE`)T**<br>MM utility WRT|Read status registers (FCOS only)                                                 |Overlay read request (FCOS only)              |**BL(`INTEGER SINGLE`)T**<br>Position tape request|**BL(`VMM_NAME1-STRUCTURE`)T**<br>128K MM utility read (PL9)|**BL(`CVBV_BTU_IO-STRUCTURE`)V**<br>TCS MM BITE status, read status registers|
|12 FC BITE acquisition                                                                                                                                                                         |                                                                                                      |**CL(`BIT(16)`)** RDS                                      |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|13 HFE input                                                                                                                                                                                   |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|14 HFE output                                                                                                                                                                                  |WRT                                                                                                   |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|15 MFE input                                                                                                                                                                                   |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|16 GNC OPS initial input (BITE test 4)                                                                                                                                                         |                                                                                                      |**CL(`INTEGER`)**<br>RDS                                   |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|17 IMU input                                                                                                                                                                                   |                                                                                                      |**CL(`INTEGER`)**<br>RDS                                   |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|18 IMU output                                                                                                                                                                                  |**CK**<br>WRT                                                                                         |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|19 MTU 1 RS                                                                                                                                                                                    |WRT                                                                                                   |MET reset                                                  |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|20 MTU 2 RS                                                                                                                                                                                    |WRT                                                                                                   |MET reset                                                  |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|21 MTU 3 RS                                                                                                                                                                                    |WRT                                                                                                   |MET reset                                                  |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|22 MTU all                                                                                                                                                                                     |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|23 FC C&W WRT                                                                                                                                                                                  |**CL(`DG9_FCCW_BUFFER-STRUCTURE`)**<br>WRT                                                            |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|24 NSP cyclic input                                                                                                                                                                            |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|25 FAOUT                                                                                                                                                                                       |**CL(`INTEGER`)**<br>WRT                                                                              |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|26 HDA input 1                                                                                                                                                                                 |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|27 TCS FF1                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|28 TCS FF2                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|29 TCS FF3                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|30 TCS FF4                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|31 TCS FA1                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|32 TCS FA2                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|33 TCS FA3                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|34 TCS FA4                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|35 TCS QUAD FA                                                                                                                                                                                 |**TCS**<br><br>WRT                                                                                    |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|36 TCS QUAD FF                                                                                                                                                                                 |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|37 RJD CMD A toggler                                                                                                                                                                           |**CK**<br>WRT                                                                                         |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|38 Nose wheel steering                                                                                                                                                                         |                                                                                                      |**CL(`INTEGER`)**<br>RDS                                   |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|39 MEC fire 2 fire 3                                                                                                                                                                           |**CN**<br>WRT                                                                                         |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|40 G9 one shot                                                                                                                                                                                 |**CK**<br>WRT                                                                                         |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|41 TCS modeable                                                                                                                                                                                |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|42 TCS multi-bus                                                                                                                                                                               |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|43 PF BITE acquisition                                                                                                                                                                         |                                                                                                      |**CL(`BIT(16)`)**<br>RDS                                   |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|44 PF 1 DISC                                                                                                                                                                                   |**CL(`BIT(16)`)**<br>WRT                                                                              |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|45 PF 2 DISC                                                                                                                                                                                   |**CL(`BIT(16)`)**<br>WRT                                                                              |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|46 TCS PF1                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|47 TCS PF2                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|48 SM PFM fixed outputs                                                                                                                                                                        |**CL(`BIT(16)`)**<br>Cyclic output                                                                    |**CL(`BIT(16)`)**<br>Payload bay doors                     |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|49 PSP PF1                                                                                                                                                                                     |**CM(`INTEGER`)**<br>WRT                                                                              |**CJ**<br>Status                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|50 PSP PF2                                                                                                                                                                                     |**CM(`INTEGER`)**<br>WRT                                                                              |**CJ**<br>Status                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|51 PL high rate                                                                                                                                                                                |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|52 PF low rate                                                                                                                                                                                 |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|53 Dual port 1                                                                                                                                                                                 |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|54 Dual port 2                                                                                                                                                                                 |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|55 Dual port 3                                                                                                                                                                                 |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|56 Single flex &frac12;                                                                                                                                                                        |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|57 Single flex &frac34;                                                                                                                                                                        |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|58 Single flex 5                                                                                                                                                                               |                                                                                                      |**CK**<br>RDS                                              |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|59 SM table driven out.                                                                                                                                                                        |**CL(`BIT(32)`)X**<br>WRT                                                                             |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|60 PDI                                                                                                                                                                                         |**CJ**<br>Read BSR                                                                                    |**CM(`BIT(16)`)**<br>Read switch matrix                    |**CM(`BIT(16)`)**<br>Write switch matrix                                                                                                                                                                                                                                         |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Read decom 1                                                                 |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Write decom 1                                    |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Read decom 2                                     |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Write decom 2|**BM(`SFL_ZCON-STRUCTURE`)W**<br>Read decom 3     |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Write decom 3              |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Read decom 4                                |**BM(`SFL_ZCON-STRUCTURE`)W**<br>Write decom 4|**BM(`SFL_ZCON-STRUCTURE`)W**<br>Read fetch pointer memory|**BM(`SFL_ZCON-STRUCTURE`)W**<br>Write fetch pointer memory|
|61 LDB                                                                                                                                                                                         | **CL(`CDVV_LDB_IRW-STRUCTURE`)**<br>Interrogate w/o data                                             | **CL(`CDVV_LDB_IRW-STRUCTURE`)S**<br>Interrogate with data| **CL(`CDVV_LDB_IN_BUFR-STRUCTURE`)**<br>Go-ahead                                                                                                                                                                                                                                | **CL(`CDVV_LDB_OUT_BUFR-STRUCTURE`)S**<br>Transmission enable                                                | **CL(`CDVV_LDB_IRW-STRUCTURE`)**<br>Status request                               | **CL(`BIT(16)`)U**<br>Status                                                     | **CL(`BIT(16)`)U**<br>Wave off               |                                                  |                                                            |                                                                             |
|62 TCS LB MDMs                                                                                                                                                                                 |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|63 SRB                                                                                                                                                                                         |                                                                                                      |**CK**<br>RDS (not used in PASS)                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|64 TCS SRB                                                                                                                                                                                     |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|65 MCIU in                                                                                                                                                                                     |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|66 MCIU out                                                                                                                                                                                    |WRT                                                                                                   |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|67 TCS MCIU                                                                                                                                                                                    |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|68 TCS BUS 10                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|69 TCS BUS 11                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|70 TCS BUS 14                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|71 TCS BUS 15                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|72 TCS BUS 16                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|73 TCS BUS 17                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|74 TCS BUS 20                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|75 TCS BUS 21                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|76 TCS BUS 22                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|77 TCS BUS 23                                                                                                                                                                                  |**TCS**<br>WRT                                                                                        |**TCS**<br>RDS                                             |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|78 GPS output                                                                                                                                                                                  |WRT                                                                                                   |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|79 GPS input                                                                                                                                                                                   |                                                                                                      |RDS                                                        |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |
|80 TCS MEC/EIU                                                                                                                                                                                 |**TCS**<br>WRT                                                                                        |                                                           |                                                                                                                                                                                                                                                                                 |                                                                                                              |                                                                                  |                                                                                  |                                              |                                                  |                                                            |                                                                             |

<br>
Here are the user-defined _ATRB_'s used in the table:

<pre>
  STRUCTURE CDVV_LDB_IN_BUFR RIGID:
      1 CDVV_LDB_IN_DATA ARRAY(136) INTEGER;
  STRUCTURE CDVV_LDB_IRW DENSE RIGID:
      1 CDVV_OPCODE BIT(4),
      1 CDVV_IN_MSG_LENG BIT(12);
  STRUCTURE CDVV_LDB_OUT_BUFR RIGID:
      1 CDVV_LDB_OUT_DATA ARRAY(136) INTEGER;
  STRUCTURE DG9_FCCW_BUFFER RIGID:
      1 DG9_GNC9_FF_OUT ARRAY(6,4) BIT(16);         /* FCOS OUTPUT TO FF */
  STRUCTURE DM4V_BKGD_BUF:
      1 DM4V_ZCON_ADDR NAME BIT(16) REMOTE;
  STRUCTURE VMM_NAME1 RIGID:
      1 VMM_FLLR NAME INTEGER REMOTE;
  ... <i>and more TBD</i> ...
</pre>

### `SVC` Type 25 (0x19)

* Purpose: Read GPC discretes.  Service 25 a collection of subservices, with the particular subservice determined by the second halfword (<code>CMREQ<i>xx</i></code>) of the parameter structure, usually modified by the LSB (<code>CMOP<i>xx</i></code>) of the third halfword as well.
* Invocation by HAL/S macro `CMR(NM)`

These subservices are described in the following subsections.

#### <code>CMREQ<i>xx</i></code>=1 <code>CMOP<i>xx</i></code>=1

I have no explanation of this subservice in plain English, but PASS comments (in CMRMACS.hal) imply that it is a "CONFIGURATION MANAGEMENT REQUEST".  Comments in ARAGPCSW.hal indicate that it may "REDUNDANCY MANAGE THE SYNC DISCRETES AFTER UPDATING THE SVC PARAMETER LIST."

The parameter structure `NM`, set up by the HAL/S macro `RMDSCRA`, has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:
      1  CMSVC  INTEGER,  /* 25 */
      1  CMREQ  INTEGER,  /* CMREQ<i>xx</i>=1 */
      1  CMUNUSED BIT(5), /* 0 */
      1  CMBFS  BIT(1),
      1  CMSYNC BIT(1),
      1  CMMM   BIT(1),
      1  CMOP   BIT(8);   /* CMOP<i>xx</i>=1 */
</pre>

#### <code>CMREQ<i>xx</i></code>=1 <code>CMOP<i>xx</i></code>=2

I have no plain-English description of this subservice, and there are no uses of it in PASS, as far as I can tell.

The parameter structure `NM` is set up by the HAL/S macro `RDISCRMS` and has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1   CMSVCRD INTEGER,   /* 25 */
      1   CMREQRD INTEGER,   /* CMREQ<i>xx</i>=1 */
      1   CMOPRD  INTEGER,   /* CMOP<i>xx</i>=2 */
      1   CMLOCRD NAME ATRB;
</pre>

#### <code>CMREQ<i>xx</i></code>=1 <code>CMOP<i>xx</i></code>=3

I have no plain-English description of this subservice.

The parameter structure `NM` is set up by the HAL/S macro `SETDIS` and has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE: 
      1  CMSVCS  INTEGER,  /* 25 */
      1  CMREQS  INTEGER,  /* CMREQ<i>xx</i>=1 */
      1  CMOPS   INTEGER,  /* CMOP<i>xx</i>=3 */
      1  CMASKS  BIT(16),
      1  CMASK2S BIT(16);
</pre>

#### <code>CMREQ<i>xx</i></code>=1 <code>CMOP<i>xx</i></code>=4

I have no plain-English description of service 25, request 1, op 3.

The parameter structure `NM` is set up by the HAL/S macro `RESETDIS` and has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:
      1  CMSVCRS INTEGER,  /* 25 */
      1  CMREQRS INTEGER,  /* CMREQ<i>xx</i>=1 */
      1  CMOPRS  INTEGER,  /* CMOP<i>xx</i>=4 */
      1  CMASKRS BIT(16),
      1  CMASK2RS BIT(16);
</pre>

#### <code>CMREQ<i>xx</i></code>=2 <code>CMOP<i>xx</i></code>=1

I have no plain-English description of this subservice, but comments in VCMCSLMT.hal refer to it as "SET/RESET FAIL DISCRETE".

The parameter structure `NM` is set up by the HAL/S macro `SETCAMEX` and has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1    CMSVCEX INTEGER,  /* 25 */
      1    CMREQEX INTEGER,  /* CMREQ<i>xx</i>=2 */
      1    CMOPEX  INTEGER,  /* CMOP<i>xx</i>=1 */
      1    CMASKEX BIT(16);
</pre>

#### <code>CMREQ<i>xx</i></code>=2 <code>CMOP<i>xx</i></code>=2

Comments in VCMSLMT.hal refer to this subservice as "LOAD TEST REGISTER".  The [_PASS User's Guide for OI32_](https://www.ibiblio.org/apollo/Shuttle/PASS%20USER%20GUIDE%20-%20OI32.pdf#page=988) says the following, which may be related,

> "THE IOP VOTER FAIL LATCH IS SET BY THE HARDWARE RM VOTER LOGIC WHENEVER TWO OR MORE FAIL VOTE DISCRETES ARE RECEIVED. THIS LATCH CAN ALSO BE SET BY SOFTWARE BY USING THE PROGRAM CONTROLLED OUTPUT (PCO) “LOAD TEST REGISTER.” THE FAIL LATCH SIGNAL GENERATES A CPU EXT. 0 INTERRUPT."

although ARCGPC.hal merely says more mildly "TURN OFF FAIL DISCRETES".  

The parameter structure `NM` is set up by the HAL/S macro `SETCAMIN` and has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1    CMSVCIN INTEGER,  /* 25 */
      1    CMREQIN INTEGER,  /* CMREQ<i>xx</i>=2 */
      1    CMOPIN  INTEGER,  /* CMOP<i>xx</i>=2 */
      1    CMASKIN BIT(16);
</pre>

#### <code>CMREQ<i>xx</i></code>=3

I have no plain-English description of this subservice.

The parameter structure `NM` is set up by the HAL/S macro `RSTRACE` and has the form
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID:
      1  CMSVC  INTEGER,  /* 25 */
      1  CMREQ  INTEGER;  /* CMREQ<i>xx</i>=3 */
</pre>

### `SVC` Type 26 (0x1A)

* Purpose: Perform program modifications.
* Invocation by HAL/S macro `PGMMOD(SN)`
* Setup by HAL/S macro `PMODLIST`

Parameter structure `SN`:
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID: 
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

* Purpose: Halt transaction on specified Mass Memory Unit (MMU).
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 29 (0x1D)

* Purpose: Reserved(?)
* Invocation by HAL/S macro `TBD`
* Setup by HAL/S macro `TBD`

Parameter structure:
<pre>
TBD
</pre>

### `SVC` Type 30 (0x1E)

* Purpose: Initializes Systems Software Interface Processing (SSIP) sync.
* Invocation by HAL/S macro `ISR(NM)`
* Setup by HAL/S macro `INITSYNC(NM)`

Parameter structure:  There is no parameter data other than the service code.

### `SVC` Type 31 (0x1F)

* Purpose: Performs Master Timing Unit (MTU) update
* Invocation by HAL/S macro `UPDATE_MTU(NM)`
* Setup by HAL/S macro `MTU_UPDATE`
* [See here for more information](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=1479), and [here as well](https://www.ibiblio.org/apollo/Shuttle/19770075091_1977075091.pdf#page=175).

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

* Purpose: Supports Master Timing Unit (MTU) sync and time tagging.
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

* Purpose: Performs cancellation necessary for OPS transitions.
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

* Purpose: TBD
* Invocation by HAL/S macro `STBY_CLEANUP(NM)`
* Setup by HAL/S macro `SYS_CLEAN_UP(NM)`

Parameter structure `NM`:
<pre>
  STRUCTURE NM_CLEANUP RIGID DENSE:
      1  SVCNO   INTEGER;   /* 34 */
</pre>

### `SVC` Type 35 (0x23)

* Purpose: Set/Reset Bus/Data Path masks.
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

* Purpose: Performs bus reconfiguration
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

* Purpose: User modification of Bus Control Element (BCE) chains.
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

* Purpose: Builds sync masks
* Invocation by HAL/S macro `SMR(NM)`
* Setup by HAL/S macro `SYNCMASK(NM)`

Parameter structure:  There is no data other than the service code.

### `SVC` Type 39 (0x27)

* Purpose: Forces sync failure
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

* Purpose: Pre-initializes Input/Output Queue Element (IOQE) I/O request

What I'm going to say now is somewhat speculative, because I've found no written documentation that I could understand.  You may have noticed above that there are several subservices of [service type 24](#svc-type-24-0x18) for which I have been unable as of yet to locate any setup or invocations in PASS source code.  But I notice that a suspicious number of those correspond to subservices of service type 40 as listed herein.  I think there is a relationship.  The troublesome subservices of service type 24 are the following:  HFE input, HFE output, MFE input, NSP cyclic input, SSIP ICC, MCIU read, MCIU write, HDA input1, PL high rate, GPS input, GPS output, SRB read, and OI/PL RAM.  By my count, that's 13 correspondences out of 15 total possibilities (with just DOWNLIST and LDB unaccounted for), between the subservices of service type 40 and subservices of service type 24 seemingly missing from the PASS source code.  Instead, what I think is happening is that FCOS maintains a queue of i/o requests scheduled for delayed (rather than immediate) execution, and that the reason I was unable to find direct usage of those troublesome subservices of service type 24 in the PASS code is that they were scheduled for delayed execution.  Delayed execution is set up via service type 40 and [service type 41 (see below)](#svc-type-41-0x29).

The form of the parameter structure for service type 40 is
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:
      1 DCNT    BIT(8),      /* 0 */
      1 DSVCNO  BIT(8),      /* 40 */
      1 DIONO   INTEGER;
</pre>
or occasionally
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:
      1 DCNT    BIT(8),      /* 1-4 */
      1 DSVCNO  BIT(8),      /* 40 */
      1 DIONO1  INTEGER,
      1 DIONO2  INTEGER,
      1 DIONO3  INTEGER,
      1 DIONO4  INTEGER,
      1 DIONO5  INTEGER;
</pre>
Service 40 is a collection of 15 different subservices, which can be provided one at a time using the shorter form of the parameter structure and loading the subservice number into the `DIONO` field, or else can be provided up to 5 at a time by using the longer form of the parameter structure and loading the subservice codes into the `DIONO1` through `DIONO5` fields.  The subservice codes are:

1. HFE (GNC High Frequency Executive) input.  HAL/S setup via macro `HFE1INPT`, invocation via `DIO`.
2. HFE output.  HAL/S setup via macro `HFE1OTPT`, invocation via `DIO`.
3. MFE (Mid Frequency Executive) input.  HAL/S setup via macro `MFE1INPT` and `SIO`, invocation via `DIO` and `SCHEDIO`.
4. NSP (Network Signal Processor) uplink cyclic input.  HAL/S setup via macro `NSPCYCLC` and `SIO`, invocation via `SCHEDIO`.
5. Downlist (output).  HAL/S setup via macro `DOWNLIST` and `SIO`, invocation via `DIO` and `SCHEDIO`.
6. SRB (Solid Rocket Booster) read.  HAL/S setup via macro `SRB` and `SIO`, invocation via `SCHEDIO`.
7. SSIP (Systems Software Interface Processing) ICC (Intercomputer Communications) write.  HAL/S setup via macro `ICC`, but there's no obvious invocation in PASS.
8. LDB (Landing Data Bus) i/o.  HAL/S setup via macro `LDB` and `SIO`, invocation via `SCHEDIO`.
9. MCIU (Manipulator Controller Interface Unit) read.  HAL/S setup via macro `MCIURD` and `SIO`, invocation via `SCHEDIO`.
10. MCIU write.  HAL/S setup via macro `MCIUWT`, invocation via `DIO`.
11. HDA (Housekeeping Data Acquisition) input1.  HAL/S setup via macro `HDA1INPT` and `SIO`, invocation via `SCHEDIO`.
12. PL (Payload) high rate.  HAL/S setup via macro `PLHIGH`, but there's no obvious invocation in PASS.
13. PMU (PCM Master Unit) OI/PL RAM input.  HAL/S setup via macro `PMUROIPL`, invocation via `DIO`.
14. GPS (Global Positioning System) output.  HAL/S setup via macro `GPS1OTPT` and `SIO`, invocation via `SCHEDIO`.
15. GPS input.  HAL/S setup via macro `GPS1INPT` and `SIO`, invocation via `SCHEDIO`.

Regarding `DIO`, `SIO`, and `SCHEDIO`:  `DIO` and `SCHEDIO` are both HAL/S macros that translate directly to `%SVC`, but they imply different use cases.  A HAL/S coder uses `DIO` for _one-time_ invocation of service type 40, whereas they used `SCHEDIO` for  delayed invocations via [service type 41 (see below)](#svc-type-41-0x29).  The "delayed invocation" isn't actually what it sounds like, but rather the execution of a callback function that is passed the parameter structure, and can do whatever it likes with it ... which is generally includes using `DIO` to invoke it.  If the callback function itself executes a new `SCHEDIO` as well, then the service is repeating, or in the terminology used by the Shuttle developers, "cyclic".

To illustrate how this works, let's use the example of MFE input (item 3 in the list above).  The first step in invoking service type 40 for MFE input is to use `HFE1INPT` to create a parameter structure of the type described above.  For the sake of discussion, lets call that structure `MFE_PARMS`.  That structure is perfectly fine for a one-time invocation of service type 40 via `DIO(MFE_PARMS)`.  But `MFE_PARMS` is not a suitable structure for a delayed invocation.  For that, we have to process `MFE_PARMS` via the HAL/S macro `SIO`, which will create a _new_ parameter structure (let's call it `MFE_DELAYED_PARMS`) and assign a callback function (let's call it `MFE_CALLBACK`).  The new structure (`MFE_DELAYED_PARMS`) is suitable for an invocation of [service type 41 (see below)](#svc-type-41-0x29) via the HAL/S macro `SCHEDIO`.

As I explained above, I believe that service type 40 subservices 1 through 15 are actually (or mostly) subservices of service type 24.  As it happens, the numeric codes 1 through 15 in `DIONO` don't correspond _directly_ to the numeric codes (`DDEV` and `DOPCODE`) that specify subservices in service type 24, so you may wonder how the connection between the two is made.  The connection is via the callback functions.  Consider as an example MFE input (code 3) again.  `SIO` is used to create a parameter structure for service type 41 and to attach a callback function to it, say `GEG_ASC_RTLS_MFE`.  When `GEG_ASC_RTLS_MFE` is called, it of course _knows_ that it is for MFE input, because that's the sole reason it even exists.  It thus proceeds on-the-fly to create a parameter structure for service 24's MFE-input subservice (`DDEV`=15, `DOPCODE`=2), and invoke service 24.  Or at any rate, that's my _theory_, since `GEG_ASC_RTLS_MFE` is complex enough that so far I've been unable to figure out if it's actually doing that for sure or not.

### `SVC` Type 41 (0x29)

* Purpose: Set timer-initiated I/O
* Invocation by HAL/S macro `SCHEDIO(NM)`
* Setup by HAL/S macro `SIO` or `CIO`

[See also service type 40 above](#svc-type-40-0x28).

For `SIO` setups, the parameter structure `NM` is:
<pre>
  STRUCTURE `NM`_PARM RIGID:
      1 DSVCNUM INTEGER,                /* 41 */
      1 DPROCN NAME PROGRAM,
      1 DIOSN NAME <i>XXX</i>_PL-STRUCTURE ;
</pre>
For `CIO` setups, the parameter structure `NM` is:
<pre>
  STRUCTURE `NM`_PARM RIGID:
      1 DSVCNUM  INTEGER,               /* 41 */
      1 DPROCN NAME PROGRAM,
      1 DIOSN    INTEGER;               /* 0 */
</pre>
The two cases can be distinguished in that 0 is not a proper `NAME(...)`, or more accurately, it is the `NULL` `NAME`.  Here, the `DIOSN` (`NAME`) field points to the parameter structure created for service type 40 above.

### `SVC` Type 42 (0x2A)

* Purpose: "UPLINK OPS" according to program comments in OPSUPMAC.hal.
* Invocation by HAL/S macro `OPS_SVC(SN)`
* Setup by HAL/S macro `OPS_PL(SN)`

Parameter structure `SN`:
<pre>
  STRUCTURE <i>XXX</i>_PL RIGID DENSE:                          
      1  REQ_TYPE    BIT(8),   /* REQUEST TYPE */ /* 42 */        
      1  SVC_NUM     BIT(8),   /* SVC NUMBER */   /* 0 */
      1  DWORD1      INTEGER,  /* DATA WORD 1 */          
      1  DWORD2      INTEGER;  /* DATA WORD 2 */
</pre>

### `SVC` Type 43 (0x2B)

Service 43 is a collection of subservices, with the subservice type determined by the MSB of the first halfword of the parameter structure, a field known as `REQ_TYPE`.

#### `REQ_TYPE`=1

* Purpose: Performs Master Timing Unit (MTU) time conversions.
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

* Purpose: Performs FCOS time conversions.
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
  STRUCTURE <i>XXX</i>_PL RIGID:
      1 CTRSVCNO INTEGER,  /* 47 */
      1 CTRDEVID INTEGER;
</pre>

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
  STRUCTURE <i>XXX</i>_PL RIGID:
      1 SECSVCNO INTEGER;   /* 49 */
</pre>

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
