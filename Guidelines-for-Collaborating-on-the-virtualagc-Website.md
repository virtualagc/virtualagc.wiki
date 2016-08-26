# Introduction

The former [Virtual AGC website](http://www.ibiblio.org/apollo) has been partially migrated to [its new, GitHub-hosted location](https://rburkey2005.github.io/virtualagc/index.html) primarily to aid collaborative (as opposed to individual) maintenance.  As such, it is an experiment, and could migrate back to ibiblio in the future.

The migration is only partial, because a large part of what ibiblio provides is storage for our large collection of AGC-related documentation and for the page-images the assembly listings of the various versions of the AGC software available to us.  At this writing, that amounts to about 5.5GB, and increases with every new set of AGC source code that becomes available to us.  What is hosted at GitHub is merely the "web" part, the user interface presented to users in a web-browser.

The entire contents of the website, exclusive of the archival document/listing storage mentioned above, is contained in the GitHub repository, and can be collaborated upon just as the AGC software and AGC support software provided by the project can be, by cloning the repository, making pull requests, and so on.

However, as the founder of the project, I have certain ideas about the form the website should take, and I would like to express those thoughts here.

# Temporary Technical Problem

At this writing, there happens to be a hopefully-temporary technical problem with ibiblio, in that it is no longer possible to log in and update the old website.  When this problem is fixed, the top-level web-page on the old site will simply redirect to the new site.  Unfortunately, though, until that occurs, the old website appears almost identical to the new one, except slightly more out-of-date, so it is impossible for a casual visitor to know that they are visiting the wrong site.

# Repository Structure

The main branch of the repository contains the AGC source code and the support-code used for dealing with AGC source code, such as the assembler (yaYUL), the CPU simulator (yaAGC), and so on.

The gh-pages branch of the repository contains the website materials.

# Storage Structure

TBD

# Programming

TBD
