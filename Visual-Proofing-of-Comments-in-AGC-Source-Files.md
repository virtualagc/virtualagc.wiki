_(This page is under construction.)_

# Introduction

The Virtual AGC project, among other things, transcribes AGC programs given to us only as hardcopies or scanned/photographs page images into source-code files which can be assembled into executable form, and run on the project's AGC simulator software if desired.  

Insuring the accuracy of this transcription process is extremely important.  The accuracy of the code itself is actually very easy to insure, because there are multiple cross-checking processes in place that virtually assure 100% functional accuracy.  That topic is covered elsewhere and will not be covered here.

However, accuracy of the _comments_ in the transcribed AGC source code is a different matter.  Manual inspection of the transcribed source code and manual comparison to the AGC scanned page images is, of course, possible, but it is tedious and difficult and time-consuming, and there are no metrics in place providing any assurance that such efforts converge to an accurate goal.

The topic of this wiki page is an alternate comment-proofing mechanism which is much better in every way, when it is applicable: i.e., it is less tedious, less difficult, less time-consuming, and much-more-obviously accurate.  The new comment-proofing method has no name as such, but I have typically referred to it as the "octopus/ProoferComments" method, and will continue to do so in this article.

In _neither_ case (manual proofing or octopus/ProoferComments) have any metrics been established for indicating the accuracy of the results, though metrics are indeed possible, but the nature of octopus/ProoferComments is such that it's pretty easy to get a reasonable confidence in the results, even without any numerical measure of it.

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
