## Contents

* [Introduction](#introduction)
* [`SVC` How-To](#svc-how-to)
* [Inventory of Explicit Usage in PASS](#inventory-of-explicit-usage-in-pass)
* [Inventory of Passive Usage in PASS](#inventory-of-passive-usage-in-pass)
* [`%SVCI(n)`](#svci(n))
* [Inventory of Usage in BFS](#inventory-of-usage-in-bfs)

## Introduction

Adequate documentation about this topic is not available anywhere, in so far as I'm aware, so I thought it might be useful to collect what little we understand or can guess about it in wiki form as it's discovered.  

First, the easy stuff:  In general, an `%SVC(n)` invocation in HAL/S compiles essentially directly to an invocation of the AP-101S instruction `SVC`.  

The `SVC` instruction ("supervisor call") itself is documented somewhat in the [Space Shuttle Model AP-101S Principles of Operation](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=200).  Basically, what the "supervisor call" does is to trigger an interrupt, and what the interrupt service routine is supposed to do when that happens is the part that's not documented, i.e. the part we try to understand here.

## `SVC` How-To

Here's now I _think_ it works, though I'm not sure that my simple description below captures every usage case in surviving software.  

A HAL/S statement like `%SVC(n)` is processed by the compiler like this:

* In PASS/PFS, `n` represents a kind of array or structure in which the first halfword is a code indicating the type of service requested, and the subsequent entries or fields provide a parameter list for processing that service.  
* In BFS, `n` is a literal string, or else a `CHARACTER` variable, of the form 'ATTACH _ProgramName_' or 'DETACH _ProgramName_', and I'm not sure yet how much it follows my description here in this section.  See ["Inventory of Usage in BFS"](#inventory-of-usage-in-bfs) below.
* The compiler's AP-101S code-generator emits a `SVC` instruction whose operand is a pointer to the object `n` described above.

> **Note**: It occasionally happens in PASS/PFS that `n` is simply an integer literal representing the `SVC` type.  `SVC` types are all _small_ numbers in the range 0-255, so any such literal would be processed by the HAL/S compiler by storing it in memory (as a 16-bit `INTEGER`), and presenting its address as the actual argument to `%SVC(...)`.  Thus at the AP-101S assembly-language level of the `SVC` instruction, it still corresponds to the description given above where `n` is a structure or array ... but a structure or array containing a single halfword field or entry.  In other words, using just an integer literal for `n` would be appropriate if the service required no additional data beyond the service type.

Typically in PASS/PFS, this scheme is implemented by macros (i.e., `REPLACE` statements) that hide the complexity from the programmer, while simultaneously but less-helpfully hiding it also from us.

Consider the example of I/O via `SVC`.  From the viewpoint of the PASS/PFS coder, I/O operations are not handled via `%SVC(n)`, but rather by `DIO(n)` statements.  However, `DIO` is really just defined (via include-file IOMACS.hal) as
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

Pulling all of that altogether, after expansions of all the macros, the invocation of `%SVC` really looks like this (as cleaned up a bit for readability:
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

## Inventory of Explicit Usage in PASS

Lacking adequate FCOS or PASS documentation to describe all of the `SVC` types and their associated parameter arrays, it falls to us in this section to perform an inventory of all PASS source code using the procedure described in the example in the preceding section for every `SVC` type appearing in actual PASS source code.  (It is predictable that after a substantial portion of this very-difficult task has been accomplished, contemporary documentation will magically appear which simply gives all of the answers and obsoletes the work already done, but we can't concern ourselves with that near-certainty.)

* 0x2C (44), `DISABPL`
* 0x2D (45), `ENABPL`
* 0x2E (46), `DISABNSPL`

TBD: See BMOMACS.hal

## Inventory of Passive Usage in PASS

TBD

## `%SVCI(n)`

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

> **Aside**:  You may observe that it would have been more logical to use `%SVCI(-1)` above.  You are correct, but the HAL/S compiler technically requires an integer literal or a variable as the parameter for `%SVCI(n)`.  But as you may recall `-1` is not a literal integer in HAL/S, but rather is an arithmetical expression in which the operator `-` acts on the literal number `1`. So `%SVCI(-1)` is a syntactical error in HAL/S.  An alternative would be to use `DECLARE I INTEGER INITIAL(-1)` along with `%SVCI(I)`.  Ultimately, though, with no underlying BOS to interpret any of it anyway, I just went with `%SVCI(0)` as the technically-misleading but least-invasive alternative.

It may happen that people are confused when seeing this into thinking that perhaps they should end their own source code with `%SVC(0)`.  They should _not_ do so.

Some additional explanation can be [found here](https://www.ibiblio.org/apollo/HAL.html#dangers).

## Inventory of Usage in BFS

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
