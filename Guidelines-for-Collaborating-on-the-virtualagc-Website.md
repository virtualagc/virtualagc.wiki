# Introduction

The former [Virtual AGC website](http://www.ibiblio.org/apollo) has been partially migrated, or at least mirrored, to [its new, GitHub-hosted location](https://rburkey2005.github.io/virtualagc/index.html) primarily to aid collaborative (as opposed to individual) maintenance.  As such, it is rather experimental, and may or may not take over from ibiblio as the official website in the future.

The migration will only ever be partial, because a large part of what ibiblio provides is storage for our large collection of AGC-related documentation and for the page-images the assembly listings of the various versions of the AGC software available to us.  At this writing, that amounts to about 5.5GB, and increases with every new set of AGC source code that becomes available to us.  What is hosted at GitHub is merely the "web" part, the user interface presented to users in a web-browser.

The entire contents of the website, exclusive of the archival document/listing storage mentioned above, is contained in the GitHub repository, and can be collaborated upon just as the AGC software and AGC support software provided by the project can be, by cloning the repository, making pull requests, and so on.

However, as the founder of the project, I have certain ideas about the form the website should take, and I would like to express those thoughts here.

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

I'm told that GitHub wants to limit repository sizes to <1GB, but even if our total requirements were under this limit, I think that storing large quantities of large documents which were frozen in the 1960's or 1970's, and thus are archival in nature, not subject to ongoing modification or collaboration, on a site like GitHub seems to be to be an abuse of the system.  My preferences in terms of storage are as follows:

* In the gh-pages branch on GitHub:  HTML, images (JPG, PNG, GIF) used by HTML, enlarged images gotten by clicking on thumbnail images.
* External sites:  archival storage, large PDF documents, page images of software listings, contributed materials concerning related projects not officially a part of virtualagc.

In the latter category I include materials such as those found on the ["Physical Implementations" page of the website](https://rburkey2005.github.io/virtualagc/Pultorak.html).  For example, if the Virtual AGC project has motivated you to design your own physical DSKY and you want to make all your electrical schematics, FPGA designs, and so forth available to us in a huge zipfile ... well, that's great, please do so!  But don't add that huge zipfile to the gh-pages branch in GitHub.  Instead, you have a couple of options:

* Make the availability of the material known to us (say, by emailing us or using the Virtual AGC mailing list), and let us put the material on the ibiblio site; or
* Add a link to a site of your own choosing which contains the material.  However, I'd point out that once stored at ibiblio it becomes "permanently" available for free, whereas most other choices have a lesser degree of permanence and a higher degree of price.  In other words, once you fail to pay the bills or choose to move to another site, the link you put on our site will no longer work. 

# Programming

For most of its lifetime, the Virtual AGC website, on ibiblio.org, and prior to that on sandroid.org, has been entirely static.  That is, it has consisted of pure HTML, with no JavaScript, and indeed, not even any CSS.  The focus of the website has been _content_ and universal portability, not _superficial appearance_.  You were probably able to tell that by looking, without even being told.

Over time, a certain amount of JavaScript has appeared, but only a minimal amount, which I can summarize the existing situation in just a couple of words:

* There is a file called Header.js, used to create the menu banners and Google search bars at the top of every page.
* There is some JavaScript on the [change log](https://rburkey2005.github.io/virtualagc/changes.html) to enable optional hiding of very old change messages from prior years, to avoid page clutter.
* There are _no_ giant JavaScript libraries or frameworks loaded, no jQuery, no model-controller-view nonsense, etc.

I personally would prefer to maintain this way of dealing with the site.  I shouldn't have to learn an entire framework that somebody else has foisted on me just to maintain a website, and you shouldn't have to learn one I've foisted on you.  For a collaboration, simpler is better, even if it isn't as aesthetically pleasing.

A little bit of JavaScript?  Sure ... as long as it's very little indeed and does not load any libraries from a non-virtualagc site.  (And by that I _don't_ mean that it's okay to use, say jQuery, if you first stick the JavaScript library into gh-page. It isn't. What I mean is that if I can't tell at a glance what your JavaScript is doing, I don't want it.  Big, faceless libraries do _not_ have the property of being transparent in how they operate.)

But in the main, changes which cannot be maintained without learning the characteristics of some library or framework are not welcome.  If you can't abide by this restriction, by all means feel free to clone the site and fancy it up for yourself, and make your own website from it.  But I personally would hope that such changes wouldn't be committed to our repository.

Yes, I'm a grumpy old-timer.  It's sad, I know!

# Google Search Bar

As mentioned in the preceding section, the javascript for the Google search bar is placed in the file Header.js.  At this writing, the search bar is configured to search merely www.ibiblio.org/apollo (which is appropriate as long as the content is duplicated at both sites), but could be made to search any combination of URLs, such as www.ibiblio.org/apollo + rburkey2005.github.io/virtualagc (which is appropriate if the web page is no longer duplicated at ibiblio), or those sites + other appropriate Apollo sites.

To create the search-bar javascript, you have to do this:

1. In Chrome, log into a Google account.
2. Browse to https://cse.google.com.
3. Choose the free plan w/ads, or (if you're willing to pay for it) a plan without ads.
4. Choose the sites that are supposed to be searched.
5. Replace the corresponding javascript in Header.js with the javascript you will be given.

# Validation of Changes

With a website, it's incredibly easy to have a website that works fine on your local machine, but then immediately fails once moved to the web-server.  For example, there could be missing files, which exist in local local git repo, but which you forgot to do a "git add" for, so they never get pushed to github.  There are a number of other problems of that kind that occur routinely.

We don't want problems of this kind (i.e., a broken website) to get pushed into our repository or into public view.  One thing that helps is if you attempt to validate your changes before pushing them to the upstream repository.  Some things to check for:

* Valid UTF-8.  (Our pages use charset="UTF-8".)
* All hyperlinks valid.
* Syntax-check all *.html files.
* Syntax-check all *.js files and javascript embedded in the html.
* Syntax-check all *.css files and css embedded in the html.
* (But even this doesn't cover special case like invalid html or css created by the javascript!)

Even though I've written enough of a Virtual AGC website to choke a medium-sized horse, I am not a web-developer, and don't know all of the tools that are available for accomplishing the above.  Since I work almost entirely on Linux, that's my perspective, and I'll discuss what little I know about it.

Before doing a "git commit -a ; git push", you'll always want to do the following to make sure any files you've added are included:

    git add *

though perhaps it might be good to get rid of any backup files created by editor programs before doing that.

In terms of checking the UTF-8, the common 'iconv' utility can be used.  Running the following from the command line,

    for f in *.html *.js
    do
        echo $f
        if ! iconv -f UTF-8 $f -o /dev/null
        then
            echo fail
        else
            echo success
        fi
    done

not only shows you which files passed or failed the test, but indicates the offsets into the files at which failures occurred.

The the 'checklink' utility can check hyperlinks for validity.  I use it in the following form, which checks the entire website stored in the working directory:

    checklink -r -b -q \
        --exclude ".*amazon[.]com.*" \
        --exclude-docs ".*[.]agc[.]html" \
        --exclude-docs ".*[.]aea[.]html" \
        index.html &>checklink.log
    less checklink.log

Incidentally, this command takes a long time to run (about 15 minutes just now, for me), during which time no messages will appear if there are no errors detected, so be patient.  If you insist on seeing messages, you can remove the -q switch.

This form of the command doesn't check any links going _to_ amazon.com, because amazon.com is designed to cause such checks to fail intentionally.  Checks of the links _within_ the assembly listings \*.agc.html and \*.aea.html are excluded because they are automatically generated by the **yaYUL** and **yaLEMAP** assemblers, respectively, rather than created by the web developer, so there's nothing you can do about fixing them. (Other than fixing the AGC or AEA source code or the assemblers, depending on why the bad links arose in the first place.) 

As far as "lint" checking of the html, javascript, and css, I believe there are web-based services that can assist with that, though I am not knowledgeable enough to make any recommendations.