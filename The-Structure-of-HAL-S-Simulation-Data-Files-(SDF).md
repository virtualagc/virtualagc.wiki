# Introduction

This wiki page is likely to be temporary.  I'm using it merely while I try to collect data about how SDF's are formatted, so that there will be some lasting record of what's discovered.  It's likely that sometime during that process I could discover actual documentation, in which case this page will be immediately obsoleted and possibly deleted.  

Simulation Data Files are objects created during compilation of source code written the HAL/S language.  They are created by pass 3 of the compiler (not yet implemented in the modern port, HALSFC, of the original compiler, HAL/S-FC).  They are subsequently potentially used in a variety of ways, of which those of most importance to us are (in descending order of importance):

1. Fed back into pass 1 of the compiler when compiling _other_ HAL/S source-code files.  (This importing facility is currently disabled in the modern compilers, but when fully implemented provides a transparent alternative to importing so-called "templates".  This is likely key to fixing certain intractable compilation problems; see issue #1281 and issue #1280.)
2. Fed into the HALSTAT program (not yet ported for modern use) for producing certain kinds of reports.
3. Fed into pass 4 of the compiler (not yet ported) for actual simulation purposes.

# What I've Been Told

Craig Schulenberg, the original creator of SDF's has told me various things about them, which I'll just quote verbatim here for quick reference, without any attempt to digest them.

> I believe that the OUTPUTSD code is complete and is 'universal'; it writes out to a datafile (an SDF) the 1680-byte SDF 'pages' that have been used throughout PASS3. The SDF is a series of 1680-byte fixed-length records that contain 'logical' data blocks (cells) that are interconnected by virtual memory 'pointers', a fullword broken up into a 16-bit page number (identifying a 1680 byte record within the SDF) and a 16-bit page offset. PASS3 builds up the SDF as it runs, and uses the various VMEM (VMEM1, VMEM2,...) functions (which I also wrote) to gradually put the SDF together. PASS3 reads the Symbol Table (passed to it from PASS 1 and 2), various  data arrays (also passed via common memory), and even the HALMAT. I believe that after I had ceased to be involved with the compiler, the VMEM machinery was utilized in more and more places in the earlier compiler phases (including AUXMAT, FLOMAT) as a generic way to pass large amounts of structure data  from one part of the compiler to another. Then, PASS3 just has to add its own data, allowing OUTPUTSD (SDF) to simply write the 1680-byte blocks out to the SDF fatafile. So, this is a simple process.

Here, [OUTPUTSD refers to a source-code module, written in the XPL/I language, of pass 3 of the HAL/S compiler](https://github.com/virtualagc/virtualagc/blob/master/yaShuttle/Source%20Code/PASS.REL32V0/PASS3.PROCS/OUTPUTSD.xpl).  Similarly, [VMEM<i>x</i>](https://github.com/virtualagc/virtualagc/tree/master/yaShuttle/Source%20Code/PASS.REL32V0/HALINCL) refers to various modules comprising the compiler's "virtual memory" system.

> [I] was asked to add 'SYM' cards to the HAL/S compiler (Pass 3, and then 4), I decided to 'overkill' the job by re-implementing my PDF-15 'virtual memory' functionality  in XPL, using it to actually construct the Simulation Data File (SDF) as a hierarchical structure of 'cells', interconnected by virtual memory 'pointers' (16-bit page# and 16-bit offset on the page). Each 'page' was 1680 bytes of disk space, and there was a 'paging area', with memory addresses of each in-memory 'page', usage counters, etc., so as to form a demand paging system.

> Later, [others] decided to use the VMEM functions (pointing to a different direct-access file) to pass miscellaneous information between the two phases (in addition to the HALMAT), and also into the intermediate code optimization phases (1.5, 1.25?, 1.75?). EVENTUALLY, so much data was packed into each SDF that Intermetrics was able to use SDFs 'instead of' Templates, i.e., instead of including a Compool template as ASCII source, the compiler would instead read in the SDF for the Compool since it contained: (1) the Symbol Table, (2) the Literal Table, and (3) even the HALMAT). This greatly sped up compiles since Phase 1 could simply read the SDF (via the compiler's Submonitor making calls to my SDFPKG SDF Access functions in BAL).  However, we never really need to implement SDFs for anything that we want to do, nor do we care if their availability would allow us to speed up the compilation process.

Here, [SDFPKG refers to a portion of the HAL/S compiler written in IBM/360 Basic Assembly Language (BAL)](https://github.com/virtualagc/virtualagc/tree/master/yaShuttle/Source%20Code/PASS.REL32V0/SDFPKG.ASM), which has not yet been ported in any way for use with the modern HAL/S compilers. The term Submonitor refers to BAL software that formed a bridge between the original HAL/S compiler, HAL/S-FC, and the System/360 operating system; [its source code is here](https://github.com/virtualagc/virtualagc/tree/master/yaShuttle/Source%20Code/PASS.REL32V0/MONITOR.ASM), but it is entirely unused in the modern port of the compilers since there's no System/360 operating system.  To the extent that the submonitor's functionality has been implemented, it has been done in the [XPL/I compiler's (XCOM-I) runtime library](https://github.com/virtualagc/virtualagc/blob/master/XCOM-I/runtimeC.c) and in [HAL_S_FC.py's runtime library](https://github.com/virtualagc/virtualagc/blob/master/yaShuttle/ported/xplBuiltins.py).

> I built the SDFs in the form of Virtual Memory 'databases', implemented via VM pointers within a fixed-blocksize direct access file that contained data structures like 'cells', chains, rings, dequeues, multicopy structs, etc. The SDF creation and access mechanism was to use my BAL program SDFPKG that was called via XPL functions that invoked SDFPKG functions from the Compiler/XPL Monitor.  Later, SDFs were used instead of source templates to implement the compilation process. This turned out to be much faster since SDFs were already fully digested and dense with all the information that PASS1 would need to understand the calling sequences of Comsubs and Common Functions, as well as COMPOOLs, but there was never anything wrong with having the compiler emit condensations of key information about a compilation unit as a source 'template' that would be INCLUDEd by any HAL/S compilation unit that needed to reference that previously-compiled function/comsub/Compool.

> I developed SDFPKG in maybe 1974-75, actually writing a lot of it while testing it line-by-line in the TEST mode that allowed me to set breakpoints and examine registers. Thereafter, the code remained pretty much unaltered for over 30 years and was used as-is right up to the end of the program. The only significant change that I made to the program, perhaps in the late '70s or early '80s was to replace its TTR logic. Partitioned Data Sets (PDS) have an associated list of direct disk pointers (TTRs) that each point to a successive physical data block. I used to read in the TTRs from the PDS and keep them in an internal table, thus permitting 'direct access' to a given 'page' of an SDF, thus resolving a virtual memory pointer (page# + offset on the page). However, eventually IBM found that when they 'moved' PDS datasets to other physical devices, using later utilities, that the TTRs were not recalculated and thus became garbage. So, I modified SDFPKG to read each page of a newly opened SDF member, obtaining its TTR value in the process, and saving them in a Table for further use.  Anyway, the nice thing about a PDS was that you had a 'folder' that contained individual SDF 'databases' of compiler metadata, but that which also supported direct access to any page/offset within each file, thus supporting a virtual memory demand paging environment. I later continued these ideas when I added the VMEM functions in XPL to permit the HAL/S compiler to also use a page/offset demand paging temporary file manipulation capability for passing metadata between the various compiler phases.

> I also worked on the HAL/SDL ICD (USA001556 document), and thus it contains extensive detail about the layout and contents of an SDF. Historically, HAL/S is unique because perhaps as much effort was devoted to having it generate METADATA, as was ever devoted to having it generate code.

USA001556 is [the HAL/S-FC SDL Interface Control Document](https://www.ibiblio.org/apollo/Shuttle/HAL-S-FC-SDL-INTERFACE-CONTROL-DOCUMENT.pdf), with SDL being the Software Development Lab.

> With all of that being said, it would be fairly straightforward to replace SDFs with fixed-blocksize files that could be manipulated using C, for example. It might be 500 lines of C code before all was said and done, but there would be no need for assembly language. After all, I redeveloped a similar concept using XPL (the VMEM machinery in the HAL/S compiler).

> Note that it would not be a major job to redevelop SDFPKG in C, thus allowing the compilation process to switch to its preferred method of using SDFs as input instead of processing source templates. There is a huge speed improvement when doing this, but for your purposes this is no major gain. However, having SDFPKG would allow you to compile the HALSTAT tool, and this would provide visibility over the entire HAL/S program complex. Pass 3 would be straightforward once there is an SDFPKG, and Pass 4 would be totally optional since its main use was in debugging Pass 3 as more and more data categories were added to the SDF as the decades rolled by -- first, the addition of the HALMAT, and eventually, the addition of the entire Symbol Table (and Literal Table) that would permit SDFs to be used instead of source Templates.

# Interface to SDFPKG

Looking at source code for HALSTAT and HAL/S-FC, I see a few things in XPL/I:
<pre>
CALL MONITOR(22,0,COMMTABL_ADDR);   /* INITIALIZE SDFPKG */
CALL MONITOR(22,2);   /* AUGMENT THE SDFPKG PAGING AREA */
DECLARE CALL_SDFPKG(1) LITERALLY 'CALL MONITOR(22,%1%)',
CALL_SDFPKG(2); /* TELL SDFPKG ABOUT EXTRA SPACE */
CALL_SDFPKG(4); /* RE-TRY SELECT */
</pre>
In BAL:
<pre>
         LA    R0,COMMAREA                                              00140005
         SR    R1,R1                                                    00150005
         CALL  SDFPKG                                                   00160005
         LA    R1,4                                                     00120002
         CALL  SDFPKG                                                   00130002
         LA    R1,5                                                     00160007
         CALL  SDFPKG                                                   00170002
</pre>
As far as `MONITOR(22)` is concerned, here it is in its entirety:
<pre>
*        MONITOR CALL 22 - PASS CONTROL TO THE SDF ACCESS               00251800
*        PACKAGE.  LOAD IT FROM STEPLIB IF IT IS THE FIRST CALL.        00251805
*                                                                       00251810
CALLSDF  EQU   *                                                        00251811
         AIF   (&XPL).QQ3                                               00251812
         CLI   SAVREG+3+PARM2*4,0  INITIALIZE CALL?                     00251815
         BNE   LOADED                                                   00251825
         LOAD  EP=SDFPKG                                                00251830
         ST    0,ASDFPKG                                                00251835
         L     0,SAVREG+PARM3*4 GET ADDR OF COMM AREA                   00251837
         LR    4,0                                                      00251838
         LA    5,OUTPUT5          DCB WITH ALTERNATE DDNAME             00251839
         TM    13(4),X'4' IS ALTERNATE DDNAME TO BE USED                00251841
         BO    SETSDFNM           YES, USE IT                           00251843
         LA    5,HALSDF           OTHERWISE USE DEFAULT                 00251845
         OI    13(4),X'4'                                               00251850
         USING IHADCB,5                                                 00251851
SETSDFNM MVC   32(8,4),DCBDDNAM  MOVE DDNAME INTO COMM AREA             00251852
         DROP  5                                                        00251853
LOADED   L     15,ASDFPKG                                               00251855
         L     1,SAVREG+PARM2*4  LOAD THE SDFPKG MODE AND FLAGS         00251857
         BALR  14,15          CALL SDFPKG                               00251859
         ST    15,SAVREG+PARM1*4 PASS BACK THE RETURN CODE              00251861
         CLI   SAVREG+3+PARM2*4,1  CLOSE CALL?                          00251863
         BE    DELSDF                                                   00251865
         CLI   SAVREG+3+PARM2*4,0  INIT CALL?                           00251866
         BNE   EXIT                NO                                   00251867
         LTR   15,15               SUCCESSFUL INIT?                     00251868
         BZ    EXIT                YES, RETAIN                          00251869
DELSDF   DELETE EP=SDFPKG                                               00251870
.QQ3     ANOP                                                           00251871
         B     EXIT                                                     00251872
</pre>
My interpretation of this is that in XPL/I, `SDFPKG` is accessed entirely through `MONITOR(22)`.  On each call to `MONITOR(22)`, a check is performed to see if `SDFPKG` is present in memory or not, and if not, it's loaded; i.e., `SDFPKG` gets loaded into memory on the first call to `MONITOR(22)`, and stays there subsequently unless a call to `MONITOR(22)` explicitly "closes" it.  (Why isn't `SDFPKG` just always present?  Why ever load it?  Why ever close it?)  The call looks like <code>MONITOR(22,<i>mode</i>[,<i>parm2</i>])</code>, with _parm2_ (present for _mode_=0 only) being the address of a "communications area".

The source for SDFPKG.bal itself gives the various allowed _mode_ arguments:

0. INITIALIZE
1. TERMINATE SDFPKG
2. AUGMENT PAGING AREA OR FCB AREA
3. RESCIND AUGMENTED PAGING AREA
4. SELECT FILE
5. LOCATE VIRTUAL MEMORY POINTER
6. SET DISPOSITION PARAMETERS
7. LOCATE ROOT CELL
8. FIND BLOCK CELL GIVEN #
9. FIND SYMBOL CELL GIVEN #
10. FIND STMT CELL GIVEN #
11. FIND BLOCK CELL GIVEN NAME
12. FIND SYMBOL CELL GIVEN BLK NAME/SYMB NAME
13. FIND SYMB CELL GIVEN NAME (& LST BLK)
14. FIND STMT CELL GIVEN SRN
15. FIND BLOCK NODE GIVEN #
16. FIND SYMBOL NODE GIVEN #
17. FIND STMT NODE GIVEN #
18. FIND INIT DATA AT GIVEN #
