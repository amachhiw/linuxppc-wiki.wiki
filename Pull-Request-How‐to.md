The example here is for a fixes pull request. The process is essentially the same for a next pull request, except that the tag contents will be much longer, and there are more likely to be merge conflicts etc. I will update this in future with more guidance on doing next pull requests.

Prerequisites:

Need GPG keys accessible for tag signing:
```
$ gpg --list-secret-keys
```

Clone/update maintainer scripts:

```
$ cd ~/src
$ git clone https://github.com/mpe/misc-scripts
```

## Create & setup pull request repo

It's not required to create a new repository, but it avoids any confusion with other branches or in-development code etc. The following assumes you have a bare mirror of Linus' tree in `~/src/mirrors/torvalds/linux.git`.

```
$ cd ~/tmp
$ git clone --reference ~/src/mirrors/torvalds/linux.git https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git linux-pullreq
$ cd linux-pullreq
```

The maintainer scripts include a script to setup the repository with standard settings. It adds various remotes and sets branches up etc.

```
$ ~/src/misc-scripts/maintainer/setup-repo
```

## Do a test merge

For a fixes pull request it's uncommon for there to be any conflicts, because the fixes branch generally has few commits in it, and upstream is also changing relatively slowly during the rc cycle. So for fixes the test merge is optional, but still good practice.

However for a next pull request it's important to do a test merge, and ideally immediately before the pull request is sent, because upstream changes so quickly during the merge window.

:star2:	Note that if you have `rerere` enabled the test merge may use an existing resolution and trick you into thinking there was no conflict. 
You can check with `git config --get rerere.enabled`, no output means it's disabled.

```
$ git fetch korg
$ git fetch origin
$ git checkout origin/master
$ git merge --no-commit korg/fixes
```

:white_check_mark: If there are *no* conflicts then everything is fine, just reset to throw away the uncommitted merge.

```
$ git reset --hard
```

:collision: If there are conflicts then the steps are:
 - Check if linux-next detected the conflict already, and if there was any resolution.
    - Use [this lore query](https://lore.kernel.org/all/?q=s%3Alinux-next+AND+%22powerpc+tree%22) to check for conflicts reported in linux-next.
 - Make note of each conflict so you can describe it in the pull request.
 - If a conflict is non-trivial, work out the resolution and make note of it for the pull request.

For a next pull request, it's possible for there to be a conflict between `powerpc/next` and Linus' `master` due to a commit that previously went into Linus' tree via `powerpc/fixes`.
In that case it's good to merge `powerpc/fixes` into `powerpc/next` before creating the tag and pull request, so that the conflict is resolved by us rather than asking Linus to do it.

## Pull latest fixes branch

If you just created the repo this should be a no-op:

```
$ git checkout fixes
$ git pull --ff-only
```

:star2: At this point `git log --oneline master..HEAD` should show the fixes you are intending to send as part of the pull request.

## Fetch and check latest tags

Fetch latest tags:
```
$ git fetch origin --tags
$ git fetch korg --tags
```

Check latest powerpc tag:
```
$ git tag --sort=v:refname -l "powerpc-[0-9]*" | tail -1
```

Compare it to the last pull request sent to Linus:

https://lore.kernel.org/all/?q=s%3A%22%5BGIT+PULL%5D+Please+pull+powerpc%2Flinux.git%22

If they match then you're good to go. If not then you need to refetch.

## Generating the tag

Do a dry run of the tag script to generate the initial description:

```
$ git checkout master
$ git pull --ff-only
$ git checkout fixes
$ ~/src/misc-scripts/linux/create-tag
Latest tag is powerpc-6.7-3
Base version is 6.7, tag number 3
Base tag not found, still on v6.7 release
Next tag is powerpc-6.7-4
Using base master
Wrote tag.txt

Would create tag 'powerpc-6.7-4'
powerpc fixes for 6.7 #4

 - 4b3338aaa74d powerpc/ftrace: Fix stack teardown in ftrace_no_trace BY: Naveen N Rao  [cc stable]

Thanks to:
Naveen N Rao

And thanks to (other-sobs):
...
```

The tag name/number is generated based on the current release, in this example `6.7` and the latest `powerpc` tag available.

### Edit the tag description

The draft tag description has the sha and full commit description for each
commit. This should be edited to remove the sha, and summarise each commit at a
higher level and using plain language. The emphasis should be on information
that's useful for users, eg. "Fix a bug that causes crashes when doing X", but
also makes it clear to Linus why the fixes warrant pulling at the current stage
of the development cycle.

Multiple commits may be combined into a single item, or even omitted if they are
just a minor fix. See [other pull requests](https://lore.kernel.org/all/?q=s%3A%22%5BGIT+PULL%5D+Please+pull+powerpc%2Flinux.git%22) for examples.

The thanks lines should also be combined into a single entry. The first list
of names are the commit authors, these should all be retained. Depending on how
many contributors there are the thanks line can get overly big, so it's up to
you whether to include the testers/reviewers/reporters etc.

You can also trim it based on the importance of the contributions, eg. a
drive-by review is less notable than a good bug report. Bots don't need thanks.
Also watch out for multiple entries for one person with slightly different
spelling.

Once the tag description is written, run the script again with -x and it will
create the tag using the existing `tag.txt`. 

```
$ ~/src/misc-scripts/linux/create-tag -x
Latest tag is powerpc-6.7-3
Base version is 6.7, tag number 3
Base tag not found, still on v6.7 release
Next tag is powerpc-6.7-4
Using base master
Using existing tag.txt
You may edit tag.txt now, hit enter to continue
<enter>
...
```

You'll be prompted for your GPG key to sign the tag.

The new tag should now be the latest:

```
$ git tag --sort=v:refname -l "powerpc-[0-9]*" | tail -1
```

And you should see it with:

```
$ git show powerpc-6.7-4
...
```


You can now delete tag.txt.


## Pushing the tag

Check you can connect to kernel.org with:

```
$ git ls-remote korg master
```

Validate your second factor (optional):

```
$ ssh git@gitolite.kernel.org 2fa val <token>
```

Push the tag, you may be prompted for your GPG key again:

```
$ git push korg powerpc-6.7-4
Enumerating objects: 1, done.
Counting objects: 100% (1/1), done.
Writing objects: 100% (1/1), 940 bytes | 940.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Recorded in the transparency log
remote:  manifest: updated /pub/scm/linux/kernel/git/powerpc/linux.git
remote: Done in 0.06s
remote: Notifying frontends: dfw ams sin
To gitolite.kernel.org:pub/scm/linux/kernel/git/powerpc/linux
 * [new tag]                   powerpc-6.7-4 -> powerpc-6.7-4
```


Check the web page to confirm the tag is visible. This can take ~5 minutes.

https://git.kernel.org/pub/scm/linux/kernel/git/powerpc/linux.git/tag/?h=powerpc-6.x-y


Invalidate 2FA:

```
$ ssh git@gitolite.kernel.org 2fa inval myip
```


## Generating the pull request

Run the `pullrequest` script. It uses the highest numbered tag to generate the
pull request vs `master`. It does a test merge vs `master` to generate the
diffstat. If that fails it will drop you into a shell where you need to resolve
the conflict in order to continue.

```
$ ~/src/misc-scripts/linux/pullrequest
Using head powerpc-6.7-4 vs base master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
Automatic merge went well; stopped before committing as requested
HEAD is now at 33cc938e65a9 Linux 6.7-rc4
git log --pretty=oneline --abbrev-commit -1 powerpc-6.7-4 -- 1
You can now edit pullrequest.txt, hit enter to continue
```

Edit the pullrequest in another window.

Make sure to either remove or edit the "Notable out of area changes" section.
If it's worth keeping, place it below the "Please pull" line.
See [an example](https://lore.kernel.org/all/87edvhntv0.fsf@mpe.ellerman.id.au/).

:collision: Remember to describe any conflicts and resolutions.

Once the text is OK, save the file and hit enter in the other window to continue
the script.

You'll be prompted for your GPG key to sign the pull request.

The result is in `pullrequest.txt`. It should be imported into your mailer and
sent as plain text, that should allow the GPG signature to be validated.

You can verify the text with:

```
$ cat pullrequest.txt | gpg --verify
```

:star2: You could also important the plain pull request and send it with PGP/mime
if your mailer supports that.

The Cc line is auto generated based on the contributors. If it's too long you
can trim it if necessary, or add others who might be interested.

Send the pull request, and check it appears on lore:

https://lore.kernel.org/all/?q=s%3A%22%5BGIT+PULL%5D+Please+pull+powerpc%2Flinux.git%22

## Cleanup

The repository we created is no longer needed and can be deleted.

```
$ cd
$ rm -rf ~/tmp/linux-pullreq
```

It's not compulsory to delete it, but it does promote good hygiene, ie. prevents
any mixups with old commits lying around or any other cruft that tends to
accumulate in long lived repos.
