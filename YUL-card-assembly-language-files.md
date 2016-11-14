# Background

Traditionally, the Virtual AGC project's assembler program, yaYUL, expects to find its input files in ".agc" format.  

The .agc format is similar to modern assembly languages and modern text-editing programs, and is therefore convenient (assuming "convenient" is an appropriate word for anything involving assembly language) for modern coders.  In .agc format, the code is aligned in columns, with program labels or variable names starting at column 1, followed by a column of operators or pseudo-ops, followed by a column of operands, followed by a column of comments, any or all of which can be blank.  Comments are preceded by a '#' character, because a large number text-editor programs, particularly in the Linux or Mac world, understand this convention.  However, the column alignment is relatively flexible, either spaces or tabs can be used, and so forth.

However, the original assembler from the actual Apollo program, namely YUL (or later, GAP) was not so flexible, because in that period of time there were no interactive terminals with text-editing programs on which a coder could input the code.  Rather, the code was input on punch-cards that had very inflexible rules regarding the format.  This difference has not been significant in any way up to the current time (November 2016), because there has been no way to run YUL (or GAP) anyway.  However, the source code for the original YUL program has recently become available to us, and it has become one of the long-term goals of this program to eventually run YUL, and to use YUL to assemble various AGC programs.  Since all of the existing and foreseeable AGC source code entry by the Virtual AGC program has been in terms of .agc files, which cannot be used directly with YUL, the question of making AGC source code available in a YUL-compatible format arises.

That is the topic of this wiki page.

# YUL-card File Format

