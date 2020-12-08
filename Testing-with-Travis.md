# Deprecated - Travis is no longer providing free builds for OSS

You can get Travis CI to do test builds of your branch by doing the following:
 - fork the [linuxppc](https://github.com/linuxppc/linux) repo on github.
 - configure [Travis](https://travis-ci.org) to build that repo
 - **Note you must do this on _travis-ci.org_**, not on travis-ci.com.
 - create a branch based on the `merge` branch
 - add your work on top
 - push to **your fork** of linuxppc on github

The existing `.travis.yml` in the merge branch should build a range of configs as well as the selftests.

