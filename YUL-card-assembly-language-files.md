# Background

Traditionally, the Virtual AGC project's assembler program, yaYUL, expects to find its input files in ".agc" format.  

The .agc format is similar to modern assembly languages and modern text-editing programs, and is therefore convenient (assuming "convenient" is an appropriate word for anything involving assembly language) for modern coders.  In .agc format, the code is aligned in columns, with program labels or variable names starting at column 1, followed by a column of operators or pseudo-ops, followed by a column of operands, followed by a column of comments, any or all of which can be blank.  Comments are preceded by a '#' character, because a large number text-editor programs, particularly in the Linux or Mac world, understand this convention.  However, the column alignment is relatively flexible, either spaces or tabs can be used, and so forth.

However, the original assembler from the actual Apollo program, namely YUL (or later, GAP), was not so flexible, because in that period of time there were no interactive terminals with text-editing programs on which a coder could input the code.  Rather, the code was input on punch-cards that had very inflexible rules regarding the format.  This difference has not been significant in any way up to the current time (November 2016), because there has been no way to run YUL (or GAP) anyway.  However, the source code for the original YUL program has recently become available to us, and it has become one of the long-term goals of this program to eventually run YUL, and to use YUL to assemble various AGC programs.  Since all of the existing and foreseeable AGC source code entry by the Virtual AGC program has been in terms of .agc files, which cannot be used directly with YUL, the question of making AGC source code available in a YUL-compatible format arises.

That is the topic of this wiki page.

# YUL-card File Format

The punch-card format accepted by YUL is as follows.  The card can nominally hold 80 characters, numbered 1-80, though for some reason certain types of comment cards seem to be able hold 120 characters.  The cards are strictly interpreted in terms of what appears in fixed columns:

* Column 1:  The card type is determined by the character appearing in column 1.  There are a number of card types, and the following may not be a complete list:

    blank:  A regular source-code card, with program label, operator, operand, and comment, as described earlier.

    R:  Full-line program comment.  The comment begins at column 9 and may extend to column 120.

    P:  Page name.  By "page", I mean the name that's printed at the top of every page printed out in an assembly-listing.  It is the same for all of the pages in a single "log section", and thus is generally the name of the log section.  Again, this name starts at column 9.

    A:  Half-line program comment.  This is a comment which, when printed, is intended to align with the comments printed out in source-code lines.  In other words, it is like a source-code line in which the program label, operator, and operand are all blank, but the comments is not.  The comment begins at column 41.
* Columns 2-7:  The card sequence number.  These need not be strictly sequential (i.e., there could be missing numbers), but are intended to be in increasing order for a set of cards that go together.  Though 6 columns are provided for this, the card numbers seem to normally be 4-digit, zero-padded numbers, left aligned.  In other words, the field normally has two blank spaces at the end.  Additional digits can be put into those normally-blank spaces, however, and I guess you can think of those as fractional numbers.  In other words, if you have a sequence of cards 0043, 0044, 0045, then perhaps you might stick a card in between 0043 and 0044, and number it 00435 (43.5).
* Column 8: Spacing. Basically indicates the number of line feeds following the line:

    blank:  The normal case, a single line-feed.

    2:  Two line-feeds; i.e., an extra blank line is printed out after the current line.

    4:  Four line-feeds.

    8:  A page feed.
* For the normal source-code lines (i.e., blank in column 1), the remaining fields on the card are defined as follows:

    Columns 9-16:  the line-label.  I.e., the variable name, name of the function, etc.  A unique symbolic name for the current memory location.

    Column 17: blank

    Columns 18-23: the assembly-language operator, pseudo-op, interpretive instruction, etc.

    Column 24: blank

    Columns 25-40: the assembly-language operand, packed 2nd interpretive instruction, etc.

    Columns 41-80: the program comment (_not_ prefixed by a '#' character).

# Usage with yaYUL

As I said, yaYUL traditionally accepts only .agc files as input, but can also (as of recent versions anyway) interchangeably accept YUL-card files.  It distinguishes between these by the file extension, with ".yul" indicating a YUL-card file, and anything else (though nominally ".agc") indicating a .agc file.

yaYUL can also _convert_ a .agc file to a .yul file:

> `yaYUL --to-yul=N,LOG` _INPUT_.agc >_OUTPUT_.yul

Or vice-versa:

> `yaYUL --format` _INPUT_.yul >_OUTPUT_.agc

In the former usage, _N_ is the starting card-sequence number, which yaYUL more-or-less increments with every card, and _LOG_ (must be in quotes if it contains spaces) is the name of the "log section" for that P cards, of which yaYUL inserts precisely one, near the beginning of the output file.

However, not all features supported by .yul files are supported by .agc files, or vice-versa, so there are some tradeoffs involved in this process.

## Features Supported by Native yaYUL Format (.agc) but not by YUL-Card Format (.yul)

The native yaYUL .agc format supports several features not supported natively by YUL.  These features are:

* A special kind of program comment, the ##-style, which is distinguished from the regular #-style comments in that the #-style is used for the comments originally placed into the AGC software by the actual Apollo developers, whereas the ##-style is used for comments added instead by "modern" (Virtual AGC project) developers.
* Include-files, in which assembly-language files can "include" other assembly-language files.
* HTML insertions, used for producing decorations when syntax-highlighted HTML is product by the "yaYUL --html" command.

Since yaYUL supports or partially supports several of these features in .yul files, .yul files may need a little processing before being fed into YUL itself.  Specifically, all lines in .yul files beginning with one of the following character combinations aligned at column 1 need to be discarded for YUL:

* "##"
* "#>"
* "$"

The "##" lines are either ##-style comments or ###-style HTML inclusions, and appear in the .yul files identically to the way that appear in .agc files.

There is an alternate kind of HTML inclusion supported in .agc files, namely "\<html>" style inclusions, and yaYUL does not support these in .yul files at all.  However, they have long been deprecated, and are not actually used in any current .agc files anyway.

The "#>" lines are ##-style comments that do _not_ begin at column 1, and are intended to align with the comments in regular lines of source code.  Regardless of which column (other than column 1) a ##-style comment begins in a .agc file, in a .yul file, the comment always begins at column 41 of the corresponding "#>" card.  But note that this only applies to ##-style comments preceded on the line entirely by blanks.  There is no provision at all in .yul files for ##-style comments that follow regular assembly-language source code on a line, even though .agc files support this case just fine.  Conversion like "yaYUL --to-yul" supports this case by creating a "#>" card _followed by_ a source-code card having no comment at all.

Finally, the "$" lines appear identically in .agc and .yul files. The represent source-code inclusion files.  Either a .agc or .yul file may include either .agc or .yul files.

## Features Supported by YUL-Card Format (.yul) but not Natively by yaYUL Format (.agc)

The card sequence-number field and the spacing field in .yul files are simply discarded by yaYUL, and do not affect the assembly or outputs in any way.

All card types other than blank (regular source code), R (full-line comments), or A (half-line comments) are just treated as blank lines by yaYUL.

## Consequences and Tradeoffs

In assembling .agc or .yul files ("yaYUL"), converting .yul to .agc ("yaYUL --format"), or in converting from .agc to .yul ("yaYUL --to-yul"), you can expect octals to be preserved precisely and general program appearance to be quite similar.

But you should not expect that features not common to the two formats will be preserved:

* Log-section name
* Card sequence numbers
* ##-style comments at the end of source-code lines
* True blank lines vs blank full-line comments
* etc.
