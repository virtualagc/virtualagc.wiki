## Contents

* [Introduction](#introduction)
* [`%SVC` How-To](#svc-how-to)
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
    * [`SVC` Type 50 (0x32)](#svc-type-50-0x32)
    * [`SVC` Type 51 (0x33)](#svc-type-51-0x33)
    * [`SVC` Type 52 (0x34)](#svc-type-52-0x34)
    * [`SVC` Type 53 (0x35)](#svc-type-53-0x35)
    * [`SVC` Type 54 (0x36)](#svc-type-54-0x36)
    * [`SVC` Type 55 (0x37)](#svc-type-55-0x37)
    * [`SVC` Type 56 (0x38)](#svc-type-56-0x38)
    * [`SVC` Type 57 (0x39)](#svc-type-57-0x39)
    * [`SVC` Type 58 (0x3A)](#svc-type-58-0x3A)
    * [`SVC` Type 59 (0x3B)](#svc-type-59-0x3B)
    * [`SVC` Type 60 (0x3C)](#svc-type-60-0x3C)
    * [`SVC` Type 61 (0x3D)](#svc-type-61-0x3D)
    * [`SVC` Type 62 (0x3E)](#svc-type-62-0x3E)
    * [`SVC` Type 63 (0x3F)](#svc-type-63-0x3F)
    * [`SVC` Type 64 (0x40)](#svc-type-64-0x40)
    * [`SVC` Type 65 (0x41)](#svc-type-65-0x41)
    * [`SVC` Type 66 (0x42)](#svc-type-66-0x42)
    * [`SVC` Type 67 (0x43)](#svc-type-67-0x43)
    * [`SVC` Type 68 (0x44)](#svc-type-68-0x44)
    * [`SVC` Type 69 (0x45)](#svc-type-69-0x45)
    * [`SVC` Type 70 (0x46)](#svc-type-70-0x46)
    * [`SVC` Type 71 (0x47)](#svc-type-71-0x47)
    * [`SVC` Type 72 (0x48)](#svc-type-72-0x48)
    * [`SVC` Type 73 (0x49)](#svc-type-73-0x49)
    * [`SVC` Type 74 (0x4A)](#svc-type-74-0x4A)
    * [`SVC` Type 75 (0x4B)](#svc-type-75-0x4B)
    * [`SVC` Type 76 (0x4C)](#svc-type-76-0x4C)
    * [`SVC` Type 77 (0x4D)](#svc-type-77-0x4D)
    * [`SVC` Type 78 (0x4E)](#svc-type-78-0x4E)
    * [`SVC` Type 79 (0x4F)](#svc-type-79-0x4F)
    * [`SVC` Type 80 (0x50)](#svc-type-80-0x50)
    * [`SVC` Type 81 (0x51)](#svc-type-81-0x51)
    * [`SVC` Type 82 (0x52)](#svc-type-82-0x52)
    * [`SVC` Type 83 (0x53)](#svc-type-83-0x53)
    * [`SVC` Type 84 (0x54)](#svc-type-84-0x54)
    * [`SVC` Type 85 (0x55)](#svc-type-85-0x55)
    * [`SVC` Type 86 (0x56)](#svc-type-86-0x56)
    * [`SVC` Type 87 (0x57)](#svc-type-87-0x57)
    * [`SVC` Type 88 (0x58)](#svc-type-88-0x58)
    * [`SVC` Type 89 (0x59)](#svc-type-89-0x59)
    * [`SVC` Type 90 (0x5A)](#svc-type-90-0x5A)
    * [`SVC` Type 91 (0x5B)](#svc-type-91-0x5B)
    * [`SVC` Type 92 (0x5C)](#svc-type-92-0x5C)
    * [`SVC` Type 93 (0x5D)](#svc-type-93-0x5D)
    * [`SVC` Type 94 (0x5E)](#svc-type-94-0x5E)
    * [`SVC` Type 95 (0x5F)](#svc-type-95-0x5F)
    * [`SVC` Type 96 (0x60)](#svc-type-96-0x60)
    * [`SVC` Type 97 (0x61)](#svc-type-97-0x61)
    * [`SVC` Type 98 (0x62)](#svc-type-98-0x62)
    * [`SVC` Type 99 (0x63)](#svc-type-99-0x63)
* [`%SVCI` vs `%SVC`](#svci-vs-svc)
* [`%SVC` Usage in BFS](#svc-usage-in-bfs)

## Introduction

Documentation about the HAL/S `%SVC` macro and the related AP-101S instruction `SVC` that's adequate for creating AP-101S emulators suitable for use with Space Shuttle flight software is not available anywhere, in so far as I'm aware, so I thought it might be useful to collect what little we understand or can guess about it in wiki form as it's discovered.  

First, the easy stuff:  In general, an `%SVC(n)` invocation in HAL/S compiles essentially directly to an invocation of the AP-101S instruction `SVC`.  

The `SVC` instruction ("supervisor call") itself is documented somewhat in the [Space Shuttle Model AP-101S Principles of Operation](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=200).  Basically, what the "supervisor call" does is to trigger an interrupt, and what the interrupt service routine is supposed to do when that happens is the part that's not documented, i.e. the part we try to understand here.

## `%SVC` How-To

Here's now I _think_ `%SVC` works in PASS. For BFS, you should instead see the section ["`%SVC` Usage in BFS"](#svc-usage-in-bfs) below.

A HAL/S statement like `%SVC(n)` is processed by the compiler like this:

* `n` represents a kind of array or structure in which the first halfword is a code indicating the type of service requested, and the subsequent entries or fields provide a parameter list for processing that service.  
* The compiler's AP-101S code-generator emits a `SVC` instruction whose operand is a pointer to the object `n` described above.

> **Note**: It occasionally happens in PASS/PFS that `n` is simply an integer literal representing the `SVC` type.  `SVC` types are all numbers in the range 0-255, and any such literal would be processed by the HAL/S compiler by storing it in memory (as a 16-bit `INTEGER`), and presenting its address as the actual argument to `%SVC(...)`.  Thus at the AP-101S assembly-language level of the `SVC` instruction, it still corresponds to the description given above where `n` is a structure or array ... but a structure or array containing a single halfword field or entry.  In other words, using just an integer literal for `n` would be appropriate if the service required no additional data beyond the service type.

> **Note**: Since `SVC` types are all in the numerical range of 0-255, but the halfword holding the `SVC` type is 16 bits as described above, some `SVC` types save a little memory by using the MSB of the halfword to hold some additional data.  So strictly speaking, only the LSB of the first halfword gives the `SVC` type.

Typically in PASS/PFS, this scheme is implemented by macros (i.e., `REPLACE` statements) that hide the complexity from the programmer, while simultaneously but less-helpfully hiding it also from us.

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
     1 DSVCNO INTEGER, 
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
Recall that in Intermetrics HAL/S, the `INTEGER` datatype is a halfword (16 bits), while `INTEGER DOUBLE` is a fullword (32 bits).  So as I posited earlier, the very first halfword of the structure `n` does indeed contain the `SVC` type in this example, namely 24.

Thus:  The interrupt-service routine triggered by `%SVC(CDIV_DATA_WRT)` would be expected to:

1. Check the address it's given.
2. Looking at the first halfword, see that service 24 is requested.
3. Knowing that a `CDIV_DATA_WRT_PL-STRUCTURE` is used for service 24, it should do whatever's required based on the parameters in that structure. 

## `%SVC` Usage in PASS

Lacking adequate FCOS or PASS documentation to describe all of the `SVC` types and their associated parameter arrays, it falls to us in this section to perform an inventory of all PASS source code using the procedure described in the example in the preceding section for every `SVC` type appearing in actual PASS source code.  (It is predictable that after a substantial portion of this very-difficult task has been accomplished, contemporary documentation will magically appear which simply gives all of the answers and obsoletes the work already done, but we can't concern ourselves with that near-certainty.)

### `SVC` Type 0 (0x00)

TBD


### `SVC` Type 1 (0x01)

TBD


### `SVC` Type 2 (0x02)

TBD


### `SVC` Type 3 (0x03)

TBD


### `SVC` Type 4 (0x04)

TBD


### `SVC` Type 5 (0x05)

TBD


### `SVC` Type 6 (0x06)

TBD


### `SVC` Type 7 (0x07)

TBD


### `SVC` Type 8 (0x08)

TBD


### `SVC` Type 9 (0x09)

TBD


### `SVC` Type 10 (0x0A)

TBD


### `SVC` Type 11 (0x0B)

TBD


### `SVC` Type 12 (0x0C)

TBD


### `SVC` Type 13 (0x0D)

TBD


### `SVC` Type 14 (0x0E)

TBD


### `SVC` Type 15 (0x0F)

TBD


### `SVC` Type 16 (0x10)

TBD


### `SVC` Type 17 (0x11)

TBD


### `SVC` Type 18 (0x12)

TBD


### `SVC` Type 19 (0x13)

TBD


### `SVC` Type 20 (0x14)

TBD


### `SVC` Type 21 (0x15)

TBD


### `SVC` Type 22 (0x16)

TBD


### `SVC` Type 23 (0x17)

TBD


### `SVC` Type 24 (0x18)

I can't tell you the purpose of service 24 in plain English, but here are some direct quotes from the PASS source-code file DMPMMMSG.hal that I think are relevant, with the passages I feel are _particularly_ relevant in **boldface**:
<pre>
C PURPOSE:     MM MESSAGE PROCESSOR HANDLES REQUESTS FROM THE GROUND    000100BB
C              VIA THE GSE OR ONBOARD VIA MCDS (MM CONTROL DISPLAY).    000200BB
C              TYPES OF REQUESTS HANDLED ARE:                           000300BB
<b>C                   (1) WRITE 1-128 BLOCKS OF DATA(512 16-BIT WORDS PER 000400CC
C                       BLOCK) TO MM - DATA SENT VIA LDB ONLY AND       000500BB
C                       WRITTEN TO MM ADDRESS PROVIDED IN REQUEST       000600BB</b>
C                   (2) READ 1-128 BLOCKS FROM MM AND DUMP VIA LDB ONLY 000700CC
C                       MM ADDRESS PROVIDED IN REQUEST                  000800BB
C                   (3) READ LOAD BLOCK FROM MM. MM ADRESS DERIVED FROM 000900BB
C                       PHASE TABLE .LOAD BLOCK MAY BE DUMPED VIA LDB.  001000BB
C                       REQUEST FROM LDB OR SPEC FUNCTION               001100BB
C                   (4) MERGE PATCH DATA INTO PREVIOUSLY RETRIEVED      001200BB
C                       LOAD BLOCK. REQUEST FROM LDB OR SPEC FUNCTION   001300BB
C                   (5) WRITE UPDATED LOAD BLOCK BACK TO MM . REQUEST   001400BB
C                       FROM LDB OR SPEC FUNCTION                       001500BB
C                   (6) DEU DUMP CAPABILITY DUMP DEU DATA AND SEND THE  001550CC
C                       INFORMATION TO THE GROUND.                      001575CC
C                                                                       001600BB
C INPUTS       GSE MESSAGES OR MM CONTROL DISPLAY - FORMAT SAME         001700BB
C              FOR BOTH                                                 001800BB
C                                                                       001900BB
C OUTPUTS      GSE RESPONSES AND/OR MM CONTROL DISPLAY                  002000BB
</pre>

The acronyms used above _may_ have the following meanings:
* LDB = Launch Data Bus
* MCD = Multifunction Cathode-Ray Tube (CRT) Display System
* MM = Mass Memory
* GSE = Ground Support Equipment

Invocations are via the HAL/S code `%SVC(CDIV_DATA_WRT)`, where `CDIV_DATA_WRT` is the type of structure shown below.  The comments following the fields are the initial values for the fields of `CDIV_DATA_WRT` at system power-up, but may differ at the time when the `%SVC(CDIV_DATA_WRT)` actually occurs.
<pre>
 STRUCTURE CDIV_DATA_WRT_PL RIGID DENSE: 
     1 DSVCNO INTEGER,                /* 24 */
     1 DUNUSED BIT(3),                /* OFF */
     1 DNOCS BIT(1),                  /* OFF */
     1 DRMTE BIT(1),                  /* ON */
     1 DSYNT BIT(1),                  /* OFF */
     1 DCOMF BIT(1),                  /* OFF */
     1 DICCR BIT(1),                  /* OFF */
     1 DTTAG BIT(1),                  /* OFF */
     1 DWAIT BIT(1),                  /* VMM_CMPLT */
     1 DPRTR BIT(1),                  /* ON */
     1 DSTRQ BIT(1),                  /* ON */
     1 DOTTY BIT(1),                  /* ON */
     1 DMFID BIT(3),                  /* BIN'001' */
     1 DDEV INTEGER,                  /* 11 */
     1 DOPCODE INTEGER,               /* 5 */
     1 DPRIO INTEGER,                 /* 0 */
     1 DWDCT INTEGER,                 /* 0 */
     1 DLOC NAME VMM_NAME1-STRUCTURE, /* NAME(VMM_NAME1) */ 
     1 DEVNT NAME EVENT LATCHED,      /* NAME(VMM_CMPLT) */
     1 DBLOCK INTEGER;                /* 0 */
</pre>

Here, `VMM_CMPLT` and `VMM_NAME1` are global variables used only by service 24 and the following related services:  TBD.  The fact that the `NAME(...)` form of these variables &mdash; i.e., pointers to the variables &mdash; are provided would tend to imply that the services modify these variables.

### `SVC` Type 25 (0x19)

TBD


### `SVC` Type 26 (0x1A)

TBD


### `SVC` Type 27 (0x1B)

TBD


### `SVC` Type 28 (0x1C)

TBD


### `SVC` Type 29 (0x1D)

TBD


### `SVC` Type 30 (0x1E)

TBD


### `SVC` Type 31 (0x1F)

TBD


### `SVC` Type 32 (0x20)

TBD


### `SVC` Type 33 (0x21)

TBD


### `SVC` Type 34 (0x22)

TBD


### `SVC` Type 35 (0x23)

I cannot describe the purpose of service 35 in plain English, but in PASS lingo it's described as "DATA PATH MASK MANAGEMENT", and as far as I know is used only in the so-called GPC switch monitor (ARAGPCSW.hal) via the `DO_MSK_MGMT` macro.

Service 35 is invoked as `%SVC(NM)` or `DO_MSK_MGMT(NM)`, where `NM` is a structure of the following type
<pre>
  STRUCTURE MSK_STRUCT RIGID DENSE:  
      1  REQ_TYPE BIT(8),
      1  SVC_NUM  BIT(8),    /* 35 */    
      1  VAR_DATA  INTEGER;  /* defaults to 0 at power-up */
</pre>
This is one of the rare cases [mentioned earlier](#svc-how-to) in which the service type is confined to the LSB (`SVC_NUM`) of the first halfword of the parameter structure, while the MSB (`REQ_TYPE`) is used as an additional data byte, namely one of the following,
<pre>
         REPLACE  SET_BUS          BY "HEX'81'";                        007000AA
         REPLACE  SET_STRNG        BY "HEX'83'";                        009000AA
         REPLACE  RESET_BUS        BY "HEX'01'";                        011000AA
         REPLACE  RESET_STRNG      BY "HEX'03'";                        013000AA
         REPLACE  BFCS_DISENG      BY "HEX'34'";                        014000AF
         REPLACE  RESET_CRT        BY "HEX'31'";                        014100AF
         REPLACE  RESET_PLB        BY "HEX'38'";                        014200AF
         REPLACE  SET_CRT          BY "HEX'A1'";                        014300AG
         REPLACE  SET_PLB          BY "HEX'A8'";                        014400AG
         REPLACE  RESET_BFS_FC     BY "HEX'39'";                        018500AG
         REPLACE  IO_TERM_TO_NORM  BY "HEX'F9'";                        018600AH
</pre>
though only five of these are used to `DECLARE` `MSK_STRUCT` structures in PASS, namely `ARAV_RSETCRT`, `ARAV_RSETPL`, `ARAV_RSETFC`, `ARAV_IOTERM`, and `ARAV_SETLDB`.  Thus there are service 35 invocations such as `DO_MSK_MGMT(ARAV_RSETCRT)`.

I presume that the `VAR_DATA` field of the parameter structure is used to specify stuff such as _which_ CRT is affected, but I have no explicit description of how it's used.  I do find that `VAR_DATA` is set to various values in PASS, in ways that hint at the usage:
<pre>
 ARAV_SETLDB.VAR_DATA=12;          /* MASK LDB1   DR25153   */          005930BR
 ARAV_SETLDB.VAR_DATA=13;          /* MASK LDB2   DR25153   */          005950BR
 ARAV_RSETCRT.VAR_DATA = 5 + J;                                         011800BJ (J = 1 TO 3)
</pre>

### `SVC` Type 36 (0x24)

TBD


### `SVC` Type 37 (0x25)

TBD


### `SVC` Type 38 (0x26)

TBD


### `SVC` Type 39 (0x27)

TBD


### `SVC` Type 40 (0x28)

TBD


### `SVC` Type 41 (0x29)

TBD


### `SVC` Type 42 (0x2A)

TBD


### `SVC` Type 43 (0x2B)

TBD


### `SVC` Type 44 (0x2C)

Services 44, 45, and 46 are interrelated.  While I cannot tell you exactly how they function, here's what I gather:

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

TBD


### `SVC` Type 48 (0x30)

TBD


### `SVC` Type 49 (0x31)

TBD


### `SVC` Type 50 (0x32)

TBD


### `SVC` Type 51 (0x33)

TBD


### `SVC` Type 52 (0x34)

TBD


### `SVC` Type 53 (0x35)

TBD


### `SVC` Type 54 (0x36)

TBD


### `SVC` Type 55 (0x37)

TBD


### `SVC` Type 56 (0x38)

TBD


### `SVC` Type 57 (0x39)

TBD


### `SVC` Type 58 (0x3A)

TBD


### `SVC` Type 59 (0x3B)

TBD


### `SVC` Type 60 (0x3C)

TBD


### `SVC` Type 61 (0x3D)

TBD


### `SVC` Type 62 (0x3E)

TBD


### `SVC` Type 63 (0x3F)

TBD


### `SVC` Type 64 (0x40)

TBD


### `SVC` Type 65 (0x41)

TBD


### `SVC` Type 66 (0x42)

TBD


### `SVC` Type 67 (0x43)

TBD


### `SVC` Type 68 (0x44)

TBD


### `SVC` Type 69 (0x45)

TBD


### `SVC` Type 70 (0x46)

TBD


### `SVC` Type 71 (0x47)

TBD


### `SVC` Type 72 (0x48)

TBD


### `SVC` Type 73 (0x49)

TBD


### `SVC` Type 74 (0x4A)

TBD


### `SVC` Type 75 (0x4B)

TBD


### `SVC` Type 76 (0x4C)

TBD


### `SVC` Type 77 (0x4D)

TBD


### `SVC` Type 78 (0x4E)

TBD


### `SVC` Type 79 (0x4F)

TBD


### `SVC` Type 80 (0x50)

TBD


### `SVC` Type 81 (0x51)

TBD


### `SVC` Type 82 (0x52)

TBD


### `SVC` Type 83 (0x53)

TBD


### `SVC` Type 84 (0x54)

TBD


### `SVC` Type 85 (0x55)

TBD


### `SVC` Type 86 (0x56)

TBD


### `SVC` Type 87 (0x57)

TBD


### `SVC` Type 88 (0x58)

TBD


### `SVC` Type 89 (0x59)

TBD


### `SVC` Type 90 (0x5A)

TBD


### `SVC` Type 91 (0x5B)

TBD


### `SVC` Type 92 (0x5C)

TBD


### `SVC` Type 93 (0x5D)

TBD


### `SVC` Type 94 (0x5E)

TBD


### `SVC` Type 95 (0x5F)

TBD


### `SVC` Type 96 (0x60)

TBD


### `SVC` Type 97 (0x61)

TBD


### `SVC` Type 98 (0x62)

TBD


### `SVC` Type 99 (0x63)

TBD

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
