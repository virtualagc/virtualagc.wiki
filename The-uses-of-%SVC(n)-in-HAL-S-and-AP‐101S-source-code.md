## Contents

* [Introduction](#introduction)
* [`%SVCI(n)`](#svci(n))

## Introduction

Adequate documentation about this topic is not available anywhere, in so far as I'm aware, so I thought it might be useful to collect what little we understand about it in wiki form as it's discovered.  

First, the easy stuff:  In general, a `%SVC(n);` statement in HAL/S translates essentially directly to an invocation of the AP-101S instruction `SVC` after compilation, so if you understand one you understand both.  

The `SVC` instruction ("supervisor call") itself is in fact documented well in the [Space Shuttle Model AP-101S Principles of Operation](https://www.ibiblio.org/apollo/Shuttle/Shuttle%20GPC%20Software%20Model%20AP-101S.pdf#page=200), and thus doesn't need further explanation.  But what the "supervisor call" does is to trigger an interrupt, and what the interrupt service routines is supposed to do when that happens is the part that's not documented, i.e. the part we try to understand here we try to understand here.

## `%SVCI(n)`

Besides `%SVC(n)`, the Backup Flight Software (BFS) version of the HAL/S compiler &mdash; i.e., **HALSFC** invoked with the command-line switch `--bfs` &mdash; additionally recognizes statements of the form `%SVCI(n);`.  Indeed, they are _required_ sometimes by the BFS compiler, but are not recognized or supported in any way by the Primary Flight Software (PFS) version of the compiler.  They too translate ultimately to `SVC` instructions after compilation, but not quite in the same way as `%SVC(n);` would.

These `%SVCI(n);` statements appear the end of a `PROGRAM`.  In BFS execution is organized into chains in which one `PROGRAM` after another is executed in sequence, and an `%SVCI(n);` informs the operating system either that chaining is being done to the next `PROGRAM` in the sequence (`%SVCI(1);`) or that the chain has come to an end (`%SVCI(0);`).

In HAL/S test programs here at Virtual AGC that are intended to be compilable with both the PFS and BFS forms of the HAL/S compiler, we'll typically end these programs with a line that looks like:
<pre>
Y %SVCI(0);
</pre> 
This is a form of [conditional compilation](https://www.ibiblio.org/apollo/HAL.html#cardtype), in which the `Y` in column 1 is automatically turned into a `C` (full-line comment) for the PFS form of the compiler, but to a blank for the BFS form of the compiler.  

It may happen that people are confused when seeing this into thinking that perhaps they should end their own source code with `%SVC(0);`.  They should _not_ do so.