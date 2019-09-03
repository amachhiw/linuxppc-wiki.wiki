You can get Travis CI to do test builds of your branch by doing the following:
 - clone the linuxppc repo
 - create a branch based on the `merge` branch
 - add your work on top
 - push to github

Then configure Travis to build that branch. The existing `.travis.yml` in the merge branch should build a range of configs as well as the selftests.