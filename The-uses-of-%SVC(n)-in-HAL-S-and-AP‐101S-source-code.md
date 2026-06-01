## Contents

* [Introduction](#introduction)
* [Inventory of Explicit Usage in PASS](#inventory-of-explicit-usage-in-pass)
* [Inventory of Passive Usage in PASS](#inventory-of-passive-usage-in-pass)
* [`%SVCI(n)`](#svci(n))
* [Inventory of Usage in BFS](#inventory-of-usage-in-bfs)

## Introduction

Adequate documentation about this topic is not available anywhere, in so far as I'm aware, so I thought it might be useful to collect what little we understand or can guess about it in wiki form as it's discovered.  

First, the easy stuff:  In general, an `%SVC(n);` statement in HAL/S compiles essentially directly to an invocation of the AP-101S instruction `SVC`.  

The `SVC` instruction ("supervisor call") itself is in fact documented well in the [Space Shuttle Model AP-101S Principles of Operation](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=200), and thus doesn't need further explanation.  But what the "supervisor call" does is to trigger an interrupt, and what the interrupt service routine is supposed to do when that happens is the part that's not documented, i.e. the part we try to understand here we try to understand here.

## Inventory of Explicit Usage in PASS

* 0x2C (44), `DISABPL`
* 0x2D (45), `ENABPL`
* 0x2E (46), `DISABNSPL`

TBD: See BMOMACS.hal

## Inventory of Passive Usage in PASS

TBD

## `%SVCI(n)`

Besides `%SVC(n)`, the Backup Flight Software (BFS) version of the HAL/S compiler &mdash; i.e., **HALSFC** invoked with the command-line switch `--bfs` &mdash; additionally recognizes statements of the form `%SVCI(n);`.  Indeed, they are _required_ sometimes by the BFS compiler, but are not recognized or supported in any way by the Primary Flight Software (PFS) version of the compiler.  They too translate ultimately to `SVC` instructions after compilation, but not quite in the same way as `%SVC(n);` would.

These `%SVCI(n);` statements appear the end of a `PROGRAM`.  In BFS, execution is organized into chains in which one `PROGRAM` after another is executed in sequence, and an `%SVCI(n);` informs the operating system either that chaining is being done to the next `PROGRAM` in the sequence (`%SVCI(NEXT);`, where `NEXT` is equal to 0) or that the chain has come to an end (`%SVCI(QUIT);`, where `QUIT` is equal to -1).

In HAL/S test programs here at Virtual AGC that are intended to be compilable with both the PFS and BFS forms of the HAL/S compiler, we'll typically end these programs with a line that looks like:
<pre>
Y %SVCI(0);
</pre> 
This is a form of [conditional compilation (CARDTYPE)](https://www.ibiblio.org/apollo/HAL.html#cardtype), in which the `Y` in column 1 is automatically turned into a `C` (full-line comment) for the PFS form of the compiler, but to a blank for the BFS form of the compiler.

> **Aside**:  You may observe that it would have been more logical to use `%SVCI(-1);` above.  You are correct, but the HAL/S compiler technically requires an integer literal or a variable as the parameter for `%SVCI(n)`.  But as you may recall `-1` is not a literal integer in HAL/S, but rather is an arithmetical expression in which the operator `-` acts on the literal number `1`. So `%SVCI(-1)` is a syntactical error in HAL/S.  An alternative would be to use `DECLARE I INTEGER INITIAL(-1);` along with `%SVCI(I)`.  Ultimately, though, with no underlying BOS to interpret any of it anyway, I just went with `%SVCI(0)` as the technically-misleading but least-invasive alternative.

It may happen that people are confused when seeing this into thinking that perhaps they should end their own source code with `%SVC(0);`.  They should _not_ do so.

`%SVCI(n)` will probably not need to be discussed any further here, but some additional explanation can be [found here](https://www.ibiblio.org/apollo/HAL.html#dangers).  You will, however, find that the info just given about `%SVCI(n)` is relevant in the next section below.

## Inventory of Usage in BFS

We have only small fragments of Backup Flight Software (BFS) source code, so we can't really gather a complete list of supervisor calls.  Recognize too that the underlying operating system differed in BFS vs PASS, namely the Backup Operating System (BOS) for the one and the Flight Control Operating System (FCOS) for the other, so there's no _a priori_ reason to think there's much or any correspondence between their supervisor calls.

In BFS HAL/S source code we have, all `%SVC(n);` statements can be found in one of two modules, namely `ABT_CNTL` ("ABORT CONTROL SEQUENCE") and `BEC` ("BACKUP EVENTS CONTROLLER"):

* `%SVC('ATTACH OMS_RCS_XFD');`
* `%SVC('ATTACH OPS_1_SEQ_AC');`
* `%SVC('ATTACH OPS_3_SEQ_AC');`
* `%SVC('DETACH OPS_1_SEQ_AC');`
* `%SVC('DETACH OPS_1_SEQ_AC, ME_HIP_IN');`
* `%SVC('ATTACH OPS_3_SEQ_AC, SYS_INIT');`
* `%SVC('DETACH ABT_CNTL');`
* `%SVC('DETACH ME_HIP_IN');`

These statements are interesting, in that what is passed as an argument to `%SVC(n)` is a literal character string rather than a number.  Recall, though, that in HAL/S each string is represented by a so-called "string designator", which is a 32-bit integer that provides the string's length (minus 1) and its location in memory, so that `%SVC(n)` is actually still being fed a number.

What's going on here is speculation, but I think that it relates to the discussion of `%SVCI(n)` in the preceding section.  I think that the interrupt-service routine in BOS that is triggered by `%SVC(n)` is capable of interpreting strings like these, and that the action it takes is:

* For 'ATTACH _program_' it appends the `PROGRAM` named '_program_' to the end of the execution chain.
* For 'DETACH _program_' it removes the next occurrence of the `PROGRAM` named '_program_' from the execution chain.

Both `ABT_CNTL` and `BEC` themselves end with `%SVCI(NEXT)`, so it's easy to imagine them being run with an depleted execution chain, setting up the execution chain with some desired sequence of `PROGRAM`'s, and finally ending with `%SVCI(NEXT)` to proceed to the beginning of the now-full execution chain.

There is additional info supporting my theory if we look into uses of the `SVC` instruction in BFS AP-101S assembly-language source code.  For one thing, we find this table in EQU.asm:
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
