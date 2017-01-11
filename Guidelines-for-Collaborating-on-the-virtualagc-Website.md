# Introduction

The main [Virtual AGC website](http://www.ibiblio.org/apollo) is now mirrored [here at GitHub location](https://rburkey2005.github.io/virtualagc/index.html) to facilitate maintenance, particularly collaborative authorship.

Only the user-visible portion of the website is managed in the GitHub repository, because there are many gigabytes of downloadable material (primarily scanned documents such as AGC program listings), exceeding GitHub's limitations.  However, all HTML, Javascript, and images appearing in the web-pages are maintained in the GitHub repository.

As the founder of the project and the original author of the website, I have certain ideas about the form the website should take, and I would like to express those thoughts here, though I have no way enforce any of these notions other than flapping my gums.

# Licensing

The web-pages as they were originally created and imported here, are copyrighted by me, Ronald S. Burkey.  Over the course of time, I will go in and change the existing pages to a [Creative Commons CC0](https://creativecommons.org/share-your-work/public-domain/cc0/) license, which equates more-or-less to Public Domain in the U.S.  If you create new pages, I'd prefer to use the CC0 license. The upshot of this is that I don't want to sue anybody for reusing this material, and therefore the license should reflect that (but doesn't yet).

Any imagery or other external material included in these webpages should be chosen to be compatible with that CC0 licensing.  Admittedly, that's not always easy with rather old material for which there's nobody who can be contacted, but I ask people to try their best.  The license, of course, applies only to the material on the web-page itself.

# Repository Structure

The main branch of the repository contains the AGC source code and the support-code used for dealing with AGC source code, such as the assembler (yaYUL), the CPU simulator (yaAGC), and so on.

The gh-pages branch of the repository contains the website materials.

Thus, in order to work with the website, you would first need to clone the gh-pages branch, typically into a _different_ directory than the main branch, if you are working with both.  For example, on my computer, I've cloned the main branch into git/virtualagc/ in my home directory, and I've cloned the gh-branch into git/virtualagc-website/.  Of course, those choices are up to you.

# Storage Structure

I'm told that GitHub wants to limit repository sizes to <1GB, but even if our total requirements were under this limit, I think that storing large quantities of large documents which were frozen in the 1960's or 1970's, and thus are archival in nature, not subject to ongoing modification or collaboration, on a site like GitHub, seems to be to be an abuse of the system.  My preferences in terms of storage are as follows:

* In the gh-pages branch on GitHub:  HTML, images (JPG, PNG, GIF) used by HTML, Javascript, CSS, enlarged images gotten by clicking on thumbnail images.
* At http://www.ibiblio.org/apollo or https://archive.org/details/virtualagcproject:  archival storage, large PDF documents, page images of software listings, contributed materials concerning related projects not officially a part of virtualagc.

I think of the latter two sites as "permanent", so if they were to disappear, we would seek out alternatives.  While links to the external sites other than the latter are certainly allowed, you should think of them as ephemeral rather than permanent ... and precious archival material that may disappear as soon as (say) you get tired of paying your ISP or Dropbox, or as soon as Google decides to discontinue Google Drive, are of limited utility in my eyes.

# Programming

For most of its lifetime, the Virtual AGC website, on ibiblio.org, and prior to that on sandroid.org, has been entirely static.  That is, it has consisted of pure HTML, with no JavaScript, and indeed, not even any CSS.  The focus of the website has been _content_ and universal portability, not _superficial appearance_.  You were probably able to tell that by looking, without even being told.

Over time, a certain amount of JavaScript has appeared, but only a minimal amount, which I can summarize the existing situation in just a couple of words:

* There is a file called Header.js, used to create the menu banners and Google search bars at the top of every page.
* There is some JavaScript on the [change log](https://rburkey2005.github.io/virtualagc/changes.html) to enable optional hiding of very old change messages from prior years, to avoid page clutter.
* There are _no_ giant JavaScript libraries or frameworks loaded, no jQuery, no model-controller-view nonsense, etc.

I personally would prefer to maintain this way of dealing with the site.  I shouldn't have to learn an entire framework that somebody else has foisted on me just to maintain a website, and you shouldn't have to learn one I've foisted on you.  For a collaboration, simpler is better, even if it isn't as aesthetically pleasing.

As far as Javascript is concerned, "minimal" is what we're aiming for, and "none" is even better!

# Google Search Bar

As mentioned in the preceding section, the javascript for the Google search bar is placed in the file Header.js.  At this writing, the search bar is configured to search merely www.ibiblio.org/apollo (which is appropriate as long as the content is duplicated at both sites), but could be made to search any combination of URLs.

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

Even though I've written a large-enough Virtual AGC website to choke a medium-sized horse, I am not a web-developer (as you can probably tell), and don't know all of the tools that are available for accomplishing the above.  Since I work almost entirely on Linux, that's my perspective, and I'll discuss what little I know about it.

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

# Creating New Pages

There is a file called template.html which can be used to create a new, "empty" web-page for the site.  Simply copy it and rename it.  The pages aren't really empty, because they have the same banner, Google search bar, background image, and page footer as all of the other pages on the site, but have no other content yet.

There are seven TBD's within your new HTML file that you have to fill in:

* HTML metadata \<title> of the page.
* HTML metadata author of the page.
* The displayed title of the page.
* The displayed subtitle of the page.
* Your name and email address in the page footer.  If you don't want to use your real email address, you can use info@sandroid.org, or you can change this so it's not a hyperlink (e.g., "Ron Burkey \<info AT sandroid DOT org>").
* The date you last edited the file.

The banner will already have stylistically-consistent sizing and font, relative to the remainder of the pages, but you can use markup like \<i>, \<br>, and so on, if you feel the need.

You can then fill in any HTML content you want, and presumably any CSS.  No existing page uses any CSS styling at all, so you would be consistent with the current styling if you used none in your new page.  The content all goes below the Google search box, and above the \<hr> (horizontal rule) for the page footer.

Currently all HTML, Javascript, and image files are simply stored at the root of the virtualagc-web branch.  If you feel that's too complex or that you'd like to isolate the material you're writing, feel free to create a directory under virtualagc-web to store your Javascript or images.  It would be best for your HTML to remain in the root, however, so that all of the links within the template continue to work!

# Editing Your New Page

From my experience, I would strongly suggest using [Seamonkey](http://www.seamonkey-project.org/) to edit your page (and _my_ pages too).  Seamonkey is the descendent of the Mozilla browser, as it was prior to becoming Firefox.  The significance, however, is that it has a very good WSIWYG editor, which makes editing the HTML a snap.  

To get from the Seamonkey browser to the Seamonkey editor, simply do File/EditPage.  You'll notice in doing so that the banner and Google search box disappear ... but no problem, they're really still there, but the Javascript that creates them isn't being run whilst in the editor.

Of course, if you are a nerd god who thinks that editing the HTML directly in vi means you are the bee's knees, then feel free to do that instead.

Note that continued editing can cause the HTML to become increasingly unwieldy as far as a human editor is concerned.  Typical problems are unwanted blank lines, improperly-nested HTML tags, empty opening/closing tag pairs, HTML that's appropriate for a different HTML version than specified in the DOCTYPE, and so on, as well as stuff that's simply poorly arranged in terms of horizontal indentation.  One potential solution to this is to occasionally process the HTML files with some kind of "pretty-printing" process, similar to the way we might occasionally run GNU 'indent' to clean up our C or C++ files.  The solution I have implemented is a Makefile that depends on [the 'tidy' utility, for Linux, Windows, or Mac OS X](http://www.html-tidy.org/).  The HTML files are all cleaned up in place, by doing this:

     cd Path/to/the/Directory/Containing/the/HTML/Files
     make

I have no reason to doubt that this is a safe operation, but since there's no way to verify that the files are still okay after this procedure other than to laboriously view each one, I'd recommend that this procedure be used sparingly rather than as a regular thing.

# Accessibility of Your New Page

When you are initially creating your page, you may simply want to access it with a direct link, and not have any way of easily reaching it from the remainder of the website.

When you want your page to eventually be integrated into the site so that it can be accessed in a natural way, there are two possible ways to do so:

* If it is a relatively minor topic, simply add links to your html page at natural points in the other pages.  For example, that's the way I deal with the "volunteering" page.  
* If it is a major topic, you'll want to add it to the banner that appears on every page.  That means you'll need to edit the Header.js file.  Just be careful, though:  we neither want the header to keep growing indefinitely, nor do we want to break every single page on the website (which is what will happen if you mess up Header.js)!
