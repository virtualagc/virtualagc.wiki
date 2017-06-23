# Introduction

The Virtual AGC project transcribes AGC programs, given to us only as hardcopies or scanned/photographs page images, into source-code files which can be assembled into executable form and run on the project's AGC simulator software if desired.  

Insuring the accuracy of this transcription process is extremely important.  The accuracy of the code itself is actually very easy to insure with a high degree of confidence, because:

1. The "octals" (the executable form or "rope" of the program) are transcribed and proofed separately from (and independently of) the source code.  The comment-text-proofing method described in the remainder of this wiki page can also be used to efficiently proof the so-called .binsource file containing the octals, though that is not a focus of this wiki page.
2. In addition to being proofed, the octals often have parity bits and checksums that provide additional means     of providing confidence in them. 
3. After the source code is transcribed, it is assembled, and the assembled "rope" is byte-for-byte compared to the transcribed octal rope.  The process is complete only when there is 100% agreement between the two.

It's true that errors in the source code are still possible, as long as they occur in a way that doesn't affect the contents of the rope.  For example, an error we've historically made here is to confuse the subroutine name GOTOPOOH with GOTOP00H, and as long as the same name is used _consistently_ throughout any given AGC program version, the same rope octals are produced; thus, some of our transcriptions have used the one, and some the other.  (As a point of interest, the latter reflects the actual purpose of the subroutine, but the former is more-explicitly a kind of pun with multiple possible associations, and whether or not for that reason, is the name the original developers actually used.) 

However, accuracy of the _comments_ in the transcribed AGC source code is a different matter.  For the purpose of discussion, there are three aspects of the program comments which are of interest:

* The text of the comments.
* The whitespace (blank spaces, blank lines, columnar alignment) within the comments.
* The _standard_ of correctness.  Our standard of correctness is that the transcribed source code literally match the original hardcopy, character by character, even if that includes misprints, misspellings, or outright errors.  For example, if the original printout says "TEH" rather than "THE", then "TEH" is correct.  If one wishes to supply their own commentary as to why the original is wrong, the appropriate manner is the ##-style comment.

Manual inspection of the transcribed source code and manual comparison to the AGC scanned page images is, of course, possible, but it is tedious and difficult and time-consuming, and there are no metrics in place providing any assurance that such efforts converge to an accurate goal.  Recall that a typical AGC program listing has ~1500 pages of source code.  Experience with these program listings shows that human-proofed program comments typically average 3-5 comment errors in the comment text per page, so the human-proofed AGC source files for any given AGC program version will contain thousands of errors in the comment text.  Similar comments presumably apply to the comment whitespace.

The topic of this wiki page is efficient proofing of AGC comment text to achieve much-lower error rates than unaided human proofing.  (At present, we have no more efficient method of insuring the whitespace than brute-force human proofing, though if/when a better tool presents itself, it will be covered here.)

By way of apology, I should note that the standard of correctness &mdash; 100% textual match to the printout &mdash; is _not_ the standard I used originally, back in the days when I was transcribing Luminary 131 and Colossus 249 all by myself, and never had the slightest suspicion than any other AGC versions would ever become available.  Back then, I saw my role as correcting, improving, and standardizing the comment text, to make it more smoothly readable ... and a large part of the proofing process that's going on now is to undo all of those supposed improvements, which have since propagated throughout many, many AGC versions.  I think that such an improvement process is perfectly valid, _if_ you want to do so as a completely separate source tree, clearly indicated as _not_ being the original AGC source code.  However, such an altered version has the great disadvantage that there's literally no way to check it for correctness.  Thus, an assurance that the text is as faithful a representation of the original as possible is what we're trying to achieve with this process.

# Quick Start

In brief, the efficient proofing method &mdash; referred to as the octopus/ProoferComments method &mdash; is as follows:

1. The page-imagery of the AGC program listing is processed so that:  a) the background (green and white bars or white page with black horizontal rulings) is removed and the textual contrast is enhanced so that all is left is pure black text on a pure white background; and b) the B&W image is cropped so that only program comments remain on it.
2. The comment text is taken from the transcribed AGC source-code files, and superimposed on a character by character basis, in a color-coded way, on the B&W image.  The colors are chosen so that if there is a perfect match between the page image and the source file the color is hardly noticeable, whereas the greater the mismatch the more the color and malformation of the characters are blatant.  

The images created in this way are referred to as "proofing images".

The net effect of this is that to proof using such a proofing image, you neither have to do any visual comparisons nor even to read them, but merely to run your eyes over them looking for stuff that seems "wrong".  A great advantage of this method is that once a given AGC transcription has been proofed using it, the proofing images for it can be published, and other people can very easily base additional proofing passes on that imagery, or use it to increase their confidence in the accuracy of the transcription.  

Here are some sample images, from Comanche 55 (Apollo 11 CM) to show what I mean.

The first sample proofing image, p. 966, is one in which there is an almost-perfect match between the original scanned page and the transcribed source code.  Some characters have a slight reddish or greenish fringe around them due to slight printer imperfections or slight pixel misalignment, but generally the proofing image simply looks "right":

![Page 966](https://github.com/virtualagc/virtualagc/blob/master/Tools/ProoferComments/Comanche055-0966.jpg?raw=true)

In the second sample proofing image, p. 951, however, a number of _real_ transcription errors are apparent, as well as other visual effects due to imperfections in the original AGC printout or the processing methods used to create the proofing image:

![Page 951.](https://github.com/virtualagc/virtualagc/blob/master/Tools/ProoferComments/Comanche055-0951.jpg?raw=true)

What you do with a proofing image such as this, in brief, is follow 3 simple rules:

1.  Edit [the corresponding AGC source file](https://github.com/virtualagc/virtualagc/blob/master/Comanche055/TVCMASSPROP.agc) to get rid of the errors.  
2.  Wherever anything looks messed up (i.e., there's something that doesn't look like a correctly-formed character, or especially if you see color in a proofing image), there _might_ be an error, and wherever you do not see any color, there isn't.
3.  Always consult the original scans when checking out a possible error; the proofing image may be missing text which appears in the original scans, or (rarely) vice-versa as well.

And of course, there are always exceptions.  For example, if the actual printout has an O but the transcribed source code mistakenly has a C, then you'll see a black O superimposed on a red C, with the end result being that you'll just see a black O, and the error will be invisible to you!  Well, too bad, life's not perfect, and that's just one error the tool can't help detect.

However, understanding the details does help you a little bit in knowing what's going on, so let's discuss this sample image from top to bottom:

* Down to where it says "L TC BANKCALL", it's 100% correct.  There's a little bit of red or green fringe, but no character jumps out as been misshapen, so it's all fine.  Actually, if you zoom in, you'll see that _every_ character has a colored fringe, but that you usually just can't see it at a normal scale.  But why is the fringe sometimes green and sometimes red?  The image-processing that creates the proofing image does a primitive form of optical character recognition, and as a side-effect uses green when the OCR matches the transcribed file, but red when it does not.  This isn't very significant, but just helps to highlight probable errors a little better, and downplay probable non-errors somewhat.  The crummier the image quality, of course, the more-often the fringe is red.
* The word OR with a solid-red background:  This would usually indicate that illegal characters, not present in the original printer's character-set, appeared in the transcription.  And indeed, though it will have been fixed by the time you read this, an illegal lower-case "or" appears in the transcription in place of a legal upper-case "OR".
* Next come some lines that look okay, but there are a few more-obviously red-tinged characters than before.  The Q in "L+2 RETURNS VIA Q" is a bit more suspicious than the others, since a Q looks a lot like an O or a 0 ... perhaps it should be checked against the original scans.  But in fact, it's okay, and there's a Q in the original scan as well!
* And then, there's the red&black nastiness of "IN PARTICULAR ... (TASK)".  When you see this, it means that an extra character has been added, or a character which is supposed to be there is missing, which messes up the alignment of the remainder of the line.  Removing or adding the offending character generally fixes the entire line.  In this case, some fool (i.e., me) transcribed this as "CALLED: ..." rather than "CALLED ...", so the offending character is the extra colon.
* When we get to the end of the line, there's an orange line to the margin.  This means that there was more text in the transcribed line than there were in the scanned image.  Of course, we already knew that &mdash; it was the colon that was extra &mdash; but in a lot of cases that line appears when there's no obvious error at all.  What that usually means is that there's extra punctuation (often an unwanted period) at the end of the transcribed line.
* There are number of places (4 total on the page) in which you have something that looks like a plus-sign that has a black horizontal stroke and a red vertical stroke.  This is typical of a simple one-character typo:  In the scanned image there's a '-', but in the transcription there's a ':', and when they're superposed, it just happens to look like a '+'.  
* In the lines "LEMMASS ..." and "CSMMASS ..." we see more extra/missing characters, though in this case they're missing rather than extra:  The transcription simply says "KILOGRAMS" rather than "IN KILOGRAMS".
* At the ends of those lines, MS appears in orange boxes.  The orange boxes means that there were more characters in the scanned image than in the transcription.  Again, we already knew that, but the place you most-often see this is when there's missing punctuation (usually a missing period) at the end of the line.
* In the line "BITS (15 ...", there's a red '='.  This is usually _not_ a transcription error, but rather a side-effect of the removal of the background (green-and-white bars or black horizontal rules) in the image-processing that produces the proofing images.  Sometimes this process also removes isolated equals signs.  In this case, you need to consult the original page scan (_not_ the processed image) to make sure the '=' is supposed to be there.
* Magenta vertical bar near the left edge.  Stuff in magenta represents stuff that the process has identified as being a stray marking, and has not tried to match it with any comment text.  These usually don't need to be checked out any further, unless they clearly seem to be affecting stuff that follows it on the page.  If it does, then usually the only available fix is to edit the imagery itself, which is outside the scope of this "quick start" explanation.

# Some Limitations of the Proofing Tool

* The proofing tool is presently completely insensitive to spacing, both horizontal and vertical.  To it, there is no difference between, say, "I LOVE PIZZA" and "ILO VEP IZZA".  Nor do extra (or missing) blank lines affect it.  (However, it would notice and complain if comment text that was supposed to be on one line was instead on two, or vice-versa.)
* Nor does the tool presently associate comments with their instructions.  All it cares about is that the ordering of the comment lines is correct.  So if a comment were mistakenly associated with the assembly-language instruction on the line above or below the one it was supposed to be associated with, the tool would not care.  Fortunately, this is an extremely rare error.
* The proofing tool presently relies on an OCR program called Tesseract to find the position of characters in the scanned pages, but Tesseract has the characteristic of _completely ignoring_ lines that consist entirely of '-' or of '\_' or of '=' (possibly with spaces as well).  Such lines are occasionally used as comments indicating section breaks, or as underscores of heading names in tables, or in equations as indicators of vectors or fractions.  Therefore, all such lines cannot be checked by the tool.  Moreover, part of the proofing process is to remove backgrounds from images &mdash; i.e., green-and-white horizontal bars or horizontal black rules on white pages &mdash; and that removal process separately (independently of Tesseract) _also_ tends to remove horizontal lines of '-' or '\_' or '='.  So in short, you're not going to be able to effectively proof such lines except for manually counting up how many characters are in them.
* Conversely, the latter line-removal process isn't perfect, can leave the occasional fragment behind which looks like "-" or "--".
* Certain very-similar characters are somewhat hard to distinguish for a newby, such as 'O', '0', and 'Q', or ':' and ';', or '.' and ',', or even "WITH" and "WTIH".  While this becomes easier, it never becomes perfect, and poor print quality can often exacerbate the problem:  for example, it may be difficult to distinguish a poor-quality 'M' from 'H', or even from 'N'.

This should _not_ be construed to mean that if you choose to perform a (re)proofing you would need to manually check or correct spacing and horizontal lines.  Of course, you're free to do so if you like.  However, I'm listing this stuff merely so that you won't wonder about these issues when you encounter them, and our real hope is to come up with improved proofing tools in the future that allow us to deal with these matters efficiently.

# Published Proofing Images and Completed Proofing

As mentioned earlier, one great advantage of this method is that proofing images can be posted online, and can thus become the basis of future additional proofing passes.  Also, for someone who wants to help out but not to go through the process of installing the software provided in the next section, doing one of these extra proofing passes is a simple, not very strenuous way of doing so.  Besides, since every known error has always been corrected in _published_ proofing images, almost all of the published proofing images are like the first of the two samples in the preceding section (which basically looks just like normal text), and almost nothing like the second one (which is a riotous rainbow of error) ... though admittedly, if the quality of the printing or digitization was very crummy, then there may still be a riot of color just due to that.

In this section, I provide (and hopefully keep updated) a list of links to that published proofing data, as well as the status of the comment-text proofing for all AGC program versions.  That's my intent, anyhow:

* Artemis072 &mdash; due to poor image quality, comment-proofing was done using a diff vs Comanche 55, rather than via octopus/ProoferComments.  The octals were proofed by an alternate method as well.
* Aurora12 &mdash; [comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Aurora12-CommentProofingData.zip)  The octals were proofed by an alternate method.
* Colossus237 &mdash; [comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Colossus237-CommentProofingData.zip)  The octals were proofed by an alternate method.
* Colossus249 &mdash; comment text was proofed using a 3-way diff vs Colossus237 and Comanche055, rather than by the method described in this wiki article; octopus/ProoferComments may not be applicable due to poor image quality.  The octals were proofed by an alternate method.
* Comanche055 &mdash; [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Comanche055-CommentProofingData.zip)  The octals were proofed by an alternate method.
* Luminary069 &mdash; [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Luminary069-CommentProofingData.zip)  [The octal-proofing images are here.](http://www.ibiblio.org/apollo/Downloads/Luminary069-OctalProofingData.zip)
* Luminary099 &mdash; [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Luminary099-CommentProofingData.zip)  The octals were proofed by an alternate method.
* Luminary116 &mdash; due to poor image quality the octopus/ProoferComments method wasn't used, and comment-text proofing was instead done via a 3-way diff of Luminary 99/116/131, and then afterward, via a 5-way diff of Luminary 69/99/116/131/210.  [The octal-proofing images are here.](http://www.ibiblio.org/apollo/Downloads/Luminary116-OctalProofingData.zip)
* Luminary131 &mdash; [the comment-proofing images here](http://www.ibiblio.org/apollo/Downloads/Luminary131-CommentProofingData.zip); proofing was performed against the 2017 scan vs the original ~2000 scan.  The octals were proofed by an alternate method.
* Luminary210 &mdash; [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Luminary210-CommentProofingData.zip)  [The octal-proofing images are here.](http://www.ibiblio.org/apollo/Downloads/Luminary210-OctalProofingData.zip)
* Retread44 &mdash; [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Retread44-CommentProofingData.zip)  [The octal-proofing images are here.](http://www.ibiblio.org/apollo/Downloads/Retread44-OctalProofingData.zip)
* Solarium055 &mdash; [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Solarium055-CommentProofingData.zip)  The octals were proofed by an alternate method.
* Sunburst37 &mdash;  [the comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Sunburst37-CommentProofingData.zip)  [The octal-proofing images are here.](http://www.ibiblio.org/apollo/Downloads/Sunburst37-OctalProofingData.zip)
* Sunburst120 &mdash;  [comment-proofing images here.](http://www.ibiblio.org/apollo/Downloads/Sunburst120-CommentProofingData.zip)  The octals were proofed by an alternate method.
* SuperJob &mdash; comments were not proofed by this method.  [The octal-proofing images are here](http://www.ibiblio.org/apollo/Downloads/SuperJob-OctalProofingData.zip), but note that 7/223 pages (even-numbered pages from 32-44) were not proofed by this method, because the quality of the scanned printout was too poor to support it; so if those pages were proofed, an alternate method was used.

# Brief Technical Outline of the octopus/ProoferComments Method

Regardless of what proofing methods is used, whether manual or octopus/ProoferComments, there are two inputs to it:

1. The actual scanned or photographed images of the hardcopy of the relevant AGC program.  For example, we provide the
   scans for the LGC program Sunburst 120 [in low-but-convenient resolution here](http://www.ibiblio.org/apollo/ScansForConversion/Sunburst120/) and [in high-resolution here](https://archive.org/details/yulsystemforagcr00nasa).
2. The AGC source-code files transcribed from of those images, which we either hope to verify as accurate,
   or else in which to locate and repair errors.  For example, we provide [the transcribed source code for Sunburst 120 here](https://github.com/virtualagc/virtualagc/tree/master/Sunburst120).

The program octopus.py performs the first step, which is processing the pages of the scanned AGC program listing, to remove the green-and-white bars or black horizontal rules, converting the image into pure black text on a pure-white background, and then cropping off everything that isn't a program comment.  Actually, while octopus is pretty good at doing this, it's better at the first (creating the pure black&white text) than the second (cropping it), so sometimes you encounter a page where you need to have octopus do just the first step, and then manually crop with (say) GIMP.  Usually, it's obvious from the proofing images themselves which is which.

I won't go into great detail about how to install or use octopus.py, which is in our source tree at Tools/ocr/.  Mike Stewart, the author, [covers it all in this wiki page](https://github.com/virtualagc/virtualagc/wiki/Using-OCR-for-Sunburst-Octals).  Suffice it to say that you need two command-line switches to control octopus.  One switch tunes the algorithm for a specific program listing (--luminary99, --comanche55, --luminary210A, etc.).  The second switch determines whether you simply want to create the black&white image (--no-crop) or else to crop the image to leave only comments (--comments).

My (Ron) program ProoferComments.py, in our source tree at Tools/ProoferComments/ is what's used to actually create the proofing images.  I won't go into a lot of detail about it here, because there's a lot of description [in the README](https://github.com/virtualagc/virtualagc/tree/master/Tools/ProoferComments). 

In general, you need both of these programs, and all of their prerequisites, if you're going to proof a program listing from scratch.  If you're just going to redo a proofing pass, you'll generally only need ProoferComments.

Finally, I'll note that a variant on the octopus/ProoferComments method can be used for proofing transcriptions of octal listings rather than program comments.  In this case, octopus is used somewhat differently, and rather than ProoferComments, one uses ProoferBox.py, in the source tree at Tools/Proofer/, with [its own, separate README](https://github.com/virtualagc/virtualagc/tree/master/Tools/Proofer).

