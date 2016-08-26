# Introduction

The former [Virtual AGC website](http://www.ibiblio.org/apollo) has been partially migrated to [its new, GitHub-hosted location](https://rburkey2005.github.io/virtualagc/index.html) primarily to aid collaborative (as opposed to individual) maintenance.  As such, it is an experiment, and could migrate back to ibiblio in the future.

The migration is only partial, because a large part of what ibiblio provides is storage for our large collection of AGC-related documentation and for the page-images the assembly listings of the various versions of the AGC software available to us.  At this writing, that amounts to about 5.5GB, and increases with every new set of AGC source code that becomes available to us.  What is hosted at GitHub is merely the "web" part, the user interface presented to users in a web-browser.

The entire contents of the website, exclusive of the archival document/listing storage mentioned above, is contained in the GitHub repository, and can be collaborated upon just as the AGC software and AGC support software provided by the project can be, by cloning the repository, making pull requests, and so on.

However, as the founder of the project, I have certain ideas about the form the website should take, and I would like to express those thoughts here.

# Temporary Technical Problem

At this writing, there happens to be a hopefully-temporary technical problem with ibiblio, in that it is no longer possible to log in and update the old website.  When this problem is fixed, the top-level web-page on the old site will simply redirect to the new site.  Unfortunately, though, until that occurs, the old website appears almost identical to the new one, except slightly more out-of-date, so it is impossible for a casual visitor to know that they are visiting the wrong site.

# Licensing

The web-pages as they were originally created and imported here, are copyrighted by me, Ronald S. Burkey.  Over the course of time, I will probably go in and change them all to a [Creative Commons CC0](https://creativecommons.org/share-your-work/public-domain/cc0/) license, which equates more-or-less to Public Domain in the U.S.  

However, I haven't _quite_ decided to do so yet, and you are not authorized to change the licensing of those existing pages meantime.  You are, however, licensed to make other modifications to the material, retaining my existing copyright.

That doesn't mean that I assert copyright over things like pictures and what-not that people have sent in or that I've gotten from the web or other places, and certainly not to the documents in our document library.  It refers merely to the text on the web-pages and to their structuring.  Other materials which I did not create but have merely reproduced, I have done so under the rationale either that I think they are Public Domain (in jurisdictions where that concept is meaningful, such as the U.S.), or are used in a manner consistent with the copyright principle known as "Fair Use", or else that I believe the contributor has given their assent to the use I'm making of them.

I think that any _new_ page created under this system should only be accepted for inclusion if it already has a Creative Commons CC0 license, clearly displayed, and I would recommend rejecting any new pages that do not meet that requirement.

# Other Options #

You could, of course, add material directly to the wiki, rather than attempting to add it to the website, and I would encourage you to take this route if it makes any sense to do so.  It is easier and more-convenient.  (By which I mean you could create a new page on the wiki or edit an existing one, but not, of course, to add unrelated material to this specific wiki page you're reading right now!)

# Repository Structure

The main branch of the repository contains the AGC source code and the support-code used for dealing with AGC source code, such as the assembler (yaYUL), the CPU simulator (yaAGC), and so on.

The gh-pages branch of the repository contains the website materials.

Thus, in order to work with the website, you would first need to clone the gh-pages branch, typically into a _different_ directory than the main branch, if you are working with both.  For example, on my computer, I've cloned the main branch into git/virtualagc/ in my home directory, and I've cloned the gh-branch into git/virtualagc-website/.  Of course, those choices are up to you.

# Storage Structure

I do not know the limits of the storage provided to us by GitHub, but storing large quantities of large documents which were frozen in the 1960's or 1970's, and thus are archival in nature, not subject to ongoing modification or collaboration, seems to be to be an abuse of the system.  My preferences in terms of storage are as follows:

* In the gh-pages branch on GitHub:  HTML, images (JPG, PNG, GIF) used by HTML, enlarged images gotten by clicking on thumbnail images.
* External sites:  archival storage, large PDF documents, page images of software listings, contributed materials concerning related projects not officially a part of virtualagc.

In the latter category I include materials such as those found on the ["Physical Implementations" page of the website](https://rburkey2005.github.io/virtualagc/Pultorak.html).  For example, if the Virtual AGC project has motivated you to design your own physical DSKY and you want to make all your electrical schematics, FPGA designs, and so forth available to us in a huge zipfile ... well, that's great, please do so!  But don't add that huge zipfile to the gh-pages branch in GitHub.  Instead, you have a couple of options:

* Make the availability of the material known to us (say, by emailing us or using the Virtual AGC mailing list), and let us put the material on the ibiblio site; or
* Add a link to a site of your own choosing which contains the material.  However, I'd point out that once stored at ibiblio it becomes "permanently" available for free, whereas most other choices have a lesser degree of permanence and a higher degree of price.  In other words, once you fail to pay the bills or choose to move to another site, the link you put on our site will no longer work. 

# Programming

For most of its lifetime, the Virtual AGC website, on ibiblio, and prior to that on sandroid.org, has been entirely static.  That is, it has consisted of pure HTML, with no JavaScript, and indeed, not even any CSS.  The focus of the website has been _content_ and universal portability, not _superficial appearance_.  You were probably able to tell that by looking, without even being told.

Over time, a certain amount of JavaScript has appeared, but only a minimal amount, which either should work everywhere, or else fail gracefully if JavaScript is unavailable for some reason.  (Is that even a thing any more?)  I can summarize the existing situation in just a couple of words:

* There is enough JavaScript, just a few lines, to create the Google search bars at the top of every page.
* There is some JavaScript on the [change log](https://rburkey2005.github.io/virtualagc/changes.html) to enable optional hiding of very old change messages from prior years, to avoid page clutter.
* There are _no_ external JavaScript files loaded, no jQuery, no model-controller-view nonsense, etc.

I personally would prefer to maintain this way of dealing with the site.  I shouldn't have to learn an entire framework that somebody else has foisted on me just to maintain a website, and you shouldn't have to learn one I've foisted on you.  For a collaboration, simpler is better, even if it isn't as aesthetically pleasing.

A little bit of JavaScript that will fail gracefully?  Sure ... as long as it's very little indeed and does not load any libraries from a non-virtualagc site.  (And by that I _don't_ mean that it's okay to use, say jQuery, if you first stick the JavaScript library into gh-page. It isn't. What I mean is that if I can't tell at a glance what your JavaScript is doing, I don't want it.  Big, faceless libraries do _not_ have the property of being transparent in how they operate.)

But there are indeed places in the website as it exists now, where a little extra judicious JavaScript would be an enhancement to maintainability rather than a hindrance.  For example, the header that appears at the top of every page, is a pain to maintain on those rare occasions (every few years) when it has to be changed; if it were drawn using a little JavaScript include-file, and those changes could be made in a single file, it would be hard to argue against.

But in the main, changes which cannot be maintained without learning the characteristics of some library or framework are not welcome.  If you can't abide by this restriction, by all means feel free to clone the site and fancy it up for yourself, and make your own website from it.  But I personally would hope that such changes wouldn't be committed to our repository.
