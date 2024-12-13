Notes about various maintainer things.

See the [Pull Request How-to](https://github.com/linuxppc/wiki/wiki/Pull-Request-How%E2%80%90to).

See [Applying Patches](https://github.com/linuxppc/wiki/wiki/Applying-Patches).

See [Release Process](https://github.com/linuxppc/wiki/wiki/Release-Process).

# General maintainer tasks

In no particular order:
 - Monitoring the ppc mailing list for incoming patches and discussions.
   - Note that maintainers don't have to answer every mail, other community members are also expected to contribute via reviews etc.
 - Responding to other maintainers who have queries about powerpc.
 - Providing acks for cross-architecture/generic series' that touch powerpc.
 - Responding to security issues and embargoes.

# Patchwork

Patches are tracked in the [LinuxPPC Patchwork](https://patchwork.ozlabs.org/project/linuxppc-dev/list/).

Explanation of patch statuses we use:

 - "Under Review" for patches that are being reviewed/tested. Usually set when patches are applied to `next-test` or `fixes-test`.
 - "Accepted" once patches have been merged into `next` or `fixes`.
 - "Handled Elsewhere" for patches that will be processed by another maintainer.
 - "Not Applicable" for patches for another project entirely (eg. qemu).
 - "Changes Requested" if a discussion (on or off list)  has led to a new version of the patch/series being requested.
 - "Superseded" if a newer version has been posted.
 - "RFC" for patches that are explicitly or implicitly an RFC and are not intended to be applied as-is.
 - "Rejected" for patches that have been rejected outright.
  
:star2: Note that some of the patchwork state managment can be automated using mricon's
patchwork bot, mpe has a TODO to set that up.

There is [a script](https://github.com/mpe/misc-scripts/blob/master/patchwork/pw-state)
which can help setting patch state from the command line.

It can process a range of git commits which have `Link:` tags recording the
original message-id, and set the state for the corresponding patch.

To mark all commits in `next` as accepted:

```
$ pw-state accepted next-base..next
Commits to modify:
9ec1d7486e25 David Heidelberg    (HEAD -> next-test, next) powerpc/fsl: Fix fsl,tmu-calibration to match the schema
Continue y/n? y
OK set state to Accepted for powerpc/fsl: Fix fsl,tmu-calibration to match the schema (20231212184515.82886-2-david@ixit.cz)
$
```

To mark all commits in `next-test` but not `next` as under review:

```
$ pw-state under-review next..next-test
```

It can also read message ids on stdin and set their patchwork state. For example to set messages as "Handled Elsewhere":

```
$ notmuch search --output=messages tag:pw.other and not tag:pw.done | pw-state handled-elsewhere -m
```

# Repositories

Information about the various powerpc repositories.

## Primary powerpc repository

https://git.kernel.org/pub/scm/linux/kernel/git/powerpc/linux.git/

This is the primary repository, all pull requests refer to it, this is the only
repo Linus pulls from.

If there's any discrepancy between the contents of this and other repositories,
this should be considered the source of truth. Notably for a commit to be "in
the powerpc tree", it needs to be pushed to this repository and in a known
branch, eg. `next`, `fixes`, `topic/ppc-kvm`.

Access is controlled via kernel.org admins.

Pushes are recorded in the [transparency log](https://git.kernel.org/pub/scm/infra/transparency-logs/gitolite/git/1.git/log/).

Backed up automatically to the OzLabs Gitlab.

## Github mirror

https://github.com/linuxppc/linux

Secondary mirror/staging tree. This is sometimes ahead and sometimes behind the
kernel.org tree. It is not the authoritative tree, it may be rebased or reset.

## Github CI tree

https://github.com/linuxppc/linux-ci

CI tree only. Code is usually pushed here before being merged into the main tree.
