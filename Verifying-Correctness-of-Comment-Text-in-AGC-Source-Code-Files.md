_(This page is under construction.)_

# Introduction

The Virtual AGC project transcribes AGC programs, given to us only as hardcopies or scanned/photographs page images, into source-code files which can be assembled into executable form and run on the project's AGC simulator software if desired.  

Insuring the accuracy of this transcription process is extremely important.  The accuracy of the code itself is actually very easy to insure with a high degree of confidence, because:

1. The "octals" (the executable form or "rope" of the program) are transcribed and proofed separately from (and independently of) the source code.
2. In addition to being proofed, the octals often have parity bits and checksums that provide additional means     of providing confidence in them.
3. After the source code is transcribed, it is assembled, and the assembled "rope" is byte-for-byte compared to the transcribed octal rope.  The process is complete only when there is 100% agreement between the two.

However, accuracy of the _comments_ in the transcribed AGC source code is a different matter.  For the purpose of discussion, there are two aspects of the program comments which are of interest:

* The text of the comments.
* The whitespace (blank spaces, blank lines, columnar alignment) within the comments.

Manual inspection of the transcribed source code and manual comparison to the AGC scanned page images is, of course, possible, but it is tedious and difficult and time-consuming, and there are no metrics in place providing any assurance that such efforts converge to an accurate goal.  Recall that a typical AGC program listing has ~1500 pages of source code.  Experience with these program listings shows that human-proofed program comments typically average 3-5 comment errors in the comment text per page, so the human-proofed AGC source files for any given AGC program version will contain thousands of errors in the comment text.  Similar comments presumably apply to the comment whitespace.

The topic of this wiki page is efficient proofing of AGC comment text to achieve much-lower error rates than unaided human proofing.  (At present, we have no more efficient method of insuring the whitespace than brute-force human proofing, though if/when a better tool presents itself, it will be covered here.)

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

What you do with a proofing image such as this, in brief, is to edit [the corresponding AGC source file](https://github.com/virtualagc/virtualagc/blob/master/Comanche055/TVCMASSPROP.agc) to get rid of the errors.  While the sample doesn't show _every_ possible problem, the rule is simple:  Wherever you see color, there _might_ be an error, and wherever you do not there isn't.

However, helping to understand the color codes does help you a little bit in knowing what's going on, so let's discuss this sample image from top to bottom:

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

# Published Proofing Images and Completed Proofing

As mentioned earlier, one great advantage of this method is that proofing images can be posted online, and can thus become the basis of future additional proofing passes.  In this section, I provide (and hopefully keep updated) a list of links to that published proofing data, as well as the status of the comment-text proofing for all AGC program versions.  That's my intent, anyhow:

* Artemis072 &mdash; not proofed yet; octopus/ProoferComments may not be applicable due to poor image quality.
* Aurora12 &mdash; proofed but proofing images not yet published.
* Colossus237 &mdash; not proofed yet; octopus/ProoferComments may not be applicable due to poor image quality.
* Colossus249 &mdash; not proofed yet; octopus/ProoferComments may not be applicable due to poor image quality.
* Comanche055 &mdash; only partially proofed so far.
* Luminary069 &mdash; not proofed yet
* Luminary099 &mdash; [proofing images here.](http://www.ibiblio.org/apollo/Downloads/Luminary099-CommentProofingData.zip)
* Luminary131 &mdash; not proofed yet; octopus/ProoferComments may not be applicable due to poor image quality.
* Luminary210 &mdash; only partially proofed so far.
* Retread44 &mdash; not proofed yet.  Note that the octals were also proofed using this method and [the proofing images are here.](http://www.ibiblio.org/apollo/Downloads/proofingRetread44.zip)
* Solarium055 &mdash; not proofed yet; octopus/ProoferComments may not be applicable due to poor image quality.
* Sunburst120 &mdash; proofed but proofing images not yet published.

# Brief Outline of the octopus/ProoferComments Method

Regardless of what proofing methods is used, there are two inputs to it:

1. The actual scanned or photographed images of the hardcopy of the relevant AGC program.  For example, we provide the
   scans for the LGC program Sunburst 120 [in low-but-convenient resolution here](http://www.ibiblio.org/apollo/ScansForConversion/Sunburst120/) and [in high-resolution here](https://archive.org/details/yulsystemforagcr00nasa).
2. The AGC source-code files transcribed from of those images, which we either hope to verify as accurate,
   or else in which to locate and repair errors.  For example, we provide [the transcribed source code for Sunburst 120 here](https://github.com/virtualagc/virtualagc/tree/master/Sunburst120).

_...to be continued..._

# Specifics of the Method

As mentioned above, the octopus/ProoferComments method involves two computation steps, followed by a visual inspection of the imagery produced by those steps.  As the name implies, this processing involves two programs, octopus.py and ProoferComments.py.

octopus.py is a Python program created by Mike Stewart for the purpose of assisting optical character recognition (OCR) processing of scanned AGC imagery, by removing the backgrounds (green-and-white barred paper or white paper with black horizontal lines) from such images, and providing the printed material as bi-level black&white.  Although no OCR'ing as such is done as part of the comment-proofing process, octopus.py has been coopted to perform some of the processing necessary for it.

_... to be continued..._