Notes about various maintainer things.

See the [Pull Request How-to](https://github.com/linuxppc/wiki/wiki/Pull-Request-How%E2%80%90to).

See [Applying Patches](https://github.com/linuxppc/wiki/wiki/Applying-Patches).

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
