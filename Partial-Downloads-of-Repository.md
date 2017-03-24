Sometimes users with a special purpose in mind have complained that the Virtual AGC Project's GIT repository is _too big_, and that they don't want to clone the whole thing onto their local machines just to get the few files they actually want to have.  What can be done if you want just a single file or directory, without having previously cloned the repository or downloading it as a zipfile?

Well, here's ONE WEIRD TRICK you can use, assuming you have [subversion](http://subversion.apache.org/) installed on your computer, taking advantage of GitHub's ability to export GIT repositories as subversion repositories.  Use the subversion command 

> svn export https://github.com/virtualagc/virtualagc/trunk/PATHWITHINREPO LOCALNAME

where PATHWITHINREPO is the pathname within the repository to the file or directory you want, and LOCALNAME is the name you want to give it on your local machine.  For example, here are commands to fetch just the contributed LM_Simulator/ directory and the Luminary 116 ASCENT_GUIDANCE.agc file, giving them similar names locally:

> svn export https://github.com/virtualagc/virtualagc/trunk/Contributed/LM_Simulator LM_Simulator

> svn export https://github.com/virtualagc/virtualagc/trunk/Luminary116/ASCENT_GUIDANCE.agc ASCENT_GUIDANCE.agc

