Mercuial queues (mq) is a mercurial extension for managing a _queue'' of ''patches_. Sources of reference are:
* The Hg book, "chapter 12":http://hgbook.red-bean.com/read/managing-change-with-mercurial-queues.html and "chapter 13":http://hgbook.red-bean.com/read/advanced-uses-of-mercurial-queues.html
* The mercurial wiki "MqTutorial":http://mercurial.selenic.com/wiki/MqTutorial
* The mercurial wiki "MqExtension":http://mercurial.selenic.com/wiki/MqExtension

It is very useful for saving your state when you want to switch tasks without needing to commit your current changes or clone the repo again. I find it useful to create one or more patches for each ticket I'm working on. These can easily be extracted, reviewed, updated and then committed before being pushed.

h2. Common tasks 

h3. Working on multiple tasks 

Since Mercurial 1.6 (ish), <code>hg qqueue</code> has allowed for the managing of multiple queues simultaneously, each with multiple patches.

Use <code>hg qqueue -c name</code> to create the queue, then <code>hg qqueue name</code> to switch between them.

This has the benefit of keeping your work from any interaction (where patches within one queue are necessarily ordered and must be applied in order, separate queues are truly independent).

h3. Spot an orthogonal bug 

While you're working you spot an unrelated bug. You can fix it quickly right then and have it appear in its own changeset:
# Save your current work. Either `hg qrefresh` to update the current patch or `hg qnew` to create a new one.
# Create a new patch for the bugfix `hg qnew -m 'Fix a bug' bugfix'`
# Fix the bug and `hg qrefresh` it
# Stick a ticket on here with the patch file
# Go back to your previous work with `hg qpop`
Then if your bugfix gets reviewed while you're still working on the first changes you can:
# Ensure no patches are applied with `hg qpop -a`
# Move the bugfix to the top of the stack at apply it with `hg qpush --move bugfix`
# Finish the patch (i.e. commit it into the proper history) `hg qfinish -a`  (the `-a` is for applied)