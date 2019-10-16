You can get Travis CI to do test builds of your branch by doing the following:
 - clone the linuxppc repo on github
 - create a branch based on the `merge` branch
 - add your work on top
 - push to your clone on github

Then configure Travis to build that branch.

**Note you must do this on _travis-ci.org_, not on travis-ci.com.**

The existing `.travis.yml` in the merge branch should build a range of configs as well as the selftests.