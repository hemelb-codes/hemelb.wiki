<!-- Name: SettingAutopushFromEntropyToGithub -->
<!-- Version: 3 -->
<!-- Author: miguel -->
= Preparation = 
 * Install the hg-git plugin as described in [http://hg-git.github.io] 
 * You will need a version of mercurial that supports [bookmarks](http://mercurial.selenic.com/wiki/Bookmarks)

# User mapping
 * For internal HemeLB developer names to map to github users properly, you will need to provide a file with the mapping (see example attached) and configure mercurial to use it as described [here](https://github.com/schacon/hg-git#gitauthors)
 * `hg-git` caches user mappings the first time is run. If you need to modify them and push again, you will need to `rm .hg/git-mapfile `

# Pushing
 * Follow instructions in [http://hg-git.github.io]. At the time of writing, the following commands were required:

    hg bookmark -r default master
    hg push git+ssh://git@github.com/<github_user>/<repo_name>.git

 * If the initial push is too large, you may encounter `Connection to github.com closed by remote host` errors. A way around it is breaking the push into smaller chunks:

    hg bookmark -fr 1000 master
    hg push -r 1000 git+ssh://git@github.com/UCL/hemelb.git
    hg bookmark -fr 1501 master
    hg push -r 1501 git+ssh://git@github.com/UCL/hemelb.git
    hg bookmark -fr 2000 master
    hg push -r 2000 git+ssh://git@github.com/UCL/hemelb.git
    hg bookmark -r default master
    hg push git+ssh://git@github.com/UCL/hemelb.git