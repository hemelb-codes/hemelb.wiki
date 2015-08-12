<!-- Name: MercurialConventions -->
<!-- Version: 1 -->
<!-- Author: rupert -->
## Branches and tags

Development occurs on the "default" branch

The "release" branch should be used for real simulations


### How to close a sprint
* Ensure all tickets are closed and you have all changesets pulled and merged into tip

* Choose which revision will be tagged

* Deal with any necessary merges

    $ hg tag -r <revision to tag> <dotted release version number>
(Note that if the tip is to be tagged, you can omit the `-r <revision>` from the above.)

    $ hg up release
    
    $ hg merge <dotted release version number>
    
    $ hg commit -m 'Merge <dotted release version number> into release'
    
    $ hg push