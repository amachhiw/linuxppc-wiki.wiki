The easiest way to apply patches is using `b4`. Install it with your distro
package manager, or from source if you prefer.

It is possible to apply patches just using `b4`, but some things are not
fully automated.

The following instructions describe the standard setup that I use.

## Setup

Clone/update maintainer scripts with:

```
$ cd ~/src
$ git clone https://github.com/mpe/misc-scripts
```

It's preferable to use a standalone repository for applying patches, ie. not a
repository that you use for other development. Just to avoid any confusion or
cross contamination.

The instructions here describe creating a new repository, however it's not
required to create a new repository every time you apply a patch or set of
patches. It is good practice to create a fresh repository from time to time
though, perhaps once per release.

The following assumes you have a bare mirror of Linus' tree in `~/src/mirrors/torvalds/linux.git`.

```
$ cd ~/src
$ git clone --reference ~/src/mirrors/torvalds/linux.git https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git linux-upstream
$ cd linux-upstream
```

The maintainer scripts include a script to setup the repository with standard
settings. It adds various remotes and sets branches up etc.

```
$ ~/src/misc-scripts/maintainer/setup-repo
```

That setups includes some b4 settings, as well as setting up the
`commit-msg-hook` which does various things like adding the `Link:` tag,
de-duping Sign-offs etc.

## Applying a patch

To apply a patch you can use the wrapper script `pwa`, which handles either a
patchwork id (from linuxppc-dev patchwork), or a raw message id. It also adds
standard `b4` flags.

```
$ cd ~/src/linux-upstream
$ git checkout fixes-test  # or next-test
$ ~/src/misc-scripts/maintainer/pwa <patch id or message id>
```

For example:
```
$ pwa 20231219092309.118151-1-vaibhav@linux.ibm.com
Running: b4 am -s -l -t -o /tmp/tmp1u6j4kei  20231219092309.118151-1-vaibhav@linux.ibm.com
Grabbing thread from lore.kernel.org/all/20231219092309.118151-1-vaibhav@linux.ibm.com/t.mbox.gz
Analyzing 1 messages in the thread
Checking attestation on all messages, may take a moment...
---
  ✗ [PATCH] powerpc/hvcall: Reorder Nestedv2 hcall opcodes
    + Link: https://lore.kernel.org/r/20231219092309.118151-1-vaibhav@linux.ibm.com
    + Signed-off-by: Michael Ellerman <mpe@ellerman.id.au>
  ---
  ✗ BADSIG: DKIM/ibm.com
---
Total patches: 1
---
 Link: https://lore.kernel.org/r/20231219092309.118151-1-vaibhav@linux.ibm.com
 Base: applies clean to current tree
       git checkout -b 20231219_vaibhav_linux_ibm_com HEAD
       git am /tmp/tmp1u6j4kei/20231219_vaibhav_powerpc_hvcall_reorder_nestedv2_hcall_opcodes.mbx
b4 completed OK
Running: git am /tmp/tmp1u6j4kei/20231219_vaibhav_powerpc_hvcall_reorder_nestedv2_hcall_opcodes.mbx
Applying: powerpc/hvcall: Reorder Nestedv2 hcall opcodes
git am completed OK
OK
$
```

The exact same patch would be applied by running `pwa 1877811`.

> [!NOTE]
> The `pwa` script automatically adds your Signed-off-by when applying patches.
>
> :rotating_light: If you use `git am` manually you will need to add your SoB manually or by using `git am -s`.

## Checks

Patches should have been checked by eye before being applied, but some checks
are best done once the patch is applied.

Checkpatch can be run on the top commit with eg:

```
$ ./scripts/checkpatch.pl -g HEAD
```

But usually you want to run it on all commits that aren't upstream. So for
example for fixes:

```
$ ./scripts/checkpatch.pl -g fixes..
```

Or to check all patches between next-base and next:

```
$ ./scripts/checkpatch.pl -g next-base..next
```

Note that checkpatch warns about lots of things that are silly or debatable, so
you have to use judgement to decide whether to ignore it or not.

Other things to look out for:
 - missing/wrong sign offs
 - bad fixes/stable tags
 - trailing junk after SOBs, can happen due to rebases

## Testing

Once a commit is in `fixes-test` or `next-test`, the branch can be pushed to
github and/or kernel.org to get automated testing. The kernel test robot will do
test builds and send emails for the branches on kernel.org.

The `merge-test` branch should be updated whenever patches are added to
`fixes-test` or `next-test`, see below.

The `merge-test` branch should be pushed to the `gh-ci` remote, that will
trigger github actions to build, results can be seen [here](https://github.com/linuxppc/linux-ci/actions).

Note that the `merge` branch is used as the basis for the snowpatch checks that
are run via patchwork.

It's OK to selectively push `fixes-test` and/or `next-test` to github or kernel.org for testing.
But every few days it's good to sync up all the locations so that everything is the same in all trees.
The `check-remotes` script from the `misc-scripts` repo can be used to see which branches differ across remotes.

## Branches

Where should patches be applied?

The basic rules are:
 - fixes for the current development cycle are applied to `fixes-test`
 - changes for the next merge window are applied to `next-test`
 - significant KVM changes should be applied to `topic/ppc-kvm` (note no test branch)

The `-test` branches are not set in stone, they may be rebased, so patches can
be applied there and given some testing. If there are changes required they can
be squashed in via rebase or a patch may need to be dropped entirely.

Once the patches are tested they can be moved to `next` or `fixes`. 

## Promoting patches to fixes/next

Moving patches from the test branches should be done using a fast-forward merge,
rather than cherry picking or reapplying the patch.

eg. if `fixes-test` is one commit ahead of `fixes`, that commit can be moved
into `fixes` with:

```
$ cd ~/src/linux-upstream
$ git checkout fixes
$ git ffwd fixes-test
```

## merge and merge-test branches

The `merge` branch is a long-lived branch which contains the content of
`powerpc/next`, `powerpc/fixes` and Linus' `master` branch merged together.
There is also some CI configuration in the branch.

It should be updated semi-regularly, once the content of `next` and `fixes` have
had some testing. 

Although we try to never rebase `next` or `fixes`, it does sometimes happen.
However if they have already been merged into `merge` it becomes complicated to
unmerge those commits from `merge`, so a day or two delay before merging `next`
and `fixes` into `merge` is often a good idea.

To update `merge`:

```
$ cd ~/src/linux-upstream
$ git checkout merge
$ ~/src/misc-scripts/maintainer/auto-merge
```

It is possible for the automatic merge to fail. In that case the script will
drop you to a shell and you have to resolve the conflict before continuing. If
the conflict is too bad you can always abort the merge with `exit 1` and reset
back to a known good state.

The `merge-test` branch is a test version of `merge`. That is it merges
`powerpc/next-test`, `powerpc/fixes-test` and Linus' `master` branch. It is
regularly reset and no guarantee is made about its stability. It can be used
for testing the combined result of all pending next and fixes content in
combination with Linus' tree.

To update `merge-test`:

```
$ cd ~/src/linux-upstream
$ git checkout merge-test
$ ~/src/misc-scripts/maintainer/auto-merge
```
