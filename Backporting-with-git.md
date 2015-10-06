The easiest way to do a backport from `master` to branch to subbranch is:
<pre>
$ git checkout 1.6 
  * (you might get a "warning: refname '1.6' is ambiguous", 
  * but this does not matter in this case, IMHO, 
  * as it complains about branch name being a number, I think)
$ git pull
$ git cherry-pick &lt; masters commit number >
$ git push -u origin 1.6
$ git checkout master
</pre>

The backport commit should be very clean, so nothing else is written to the subbranch, like comitted fixes and additional NEWS notes in one single commit.

***

### **Please note:**
If using _$ git checkout origin/branchname_, you get into the 'detached HEAD' state mode, which needs you to merge with a temporary branch.

HOW TO GET OUT of 'detached HEAD' state mode:
<pre>
git checkout -b temp
git checkout temp
git diff master temp
git diff origin/master temp
git branch -f master temp
git checkout master
git branch -d temp
</pre>

