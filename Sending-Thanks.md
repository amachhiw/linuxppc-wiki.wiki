When patches are applied with `b4`, which they are if following the other instructions in the wiki, sending thanks messages can be done using `b4 ty`.

You can see what patches `b4` is tracking with `b4 ty -l`.

```
$ b4 ty -l
Currently tracking:
  1: [PATCH -next] powerpc/machdep: Remove duplicated include in svm.c
       From: Yang Li <yang.lee@linux.alibaba.com>
       Date: Thu, 07 Nov 2024 09:02:59 +0800
       Link: https://patch.msgid.link/20241107010259.46308-1-yang.lee@linux.alibaba.com
  2: [PATCH] docs: ABI: sysfs-bus-event_source-devices-vpa-pmu: Fix htmldocs errors
       From: Michael Ellerman <mpe@ellerman.id.au>
       Date: Sun, 24 Nov 2024 21:30:06 +1100
       Link: https://patch.msgid.link/20241124103006.2236073-1-mpe@ellerman.id.au
  3: [PATCH] powerpc/prom_init: Fixup missing powermac #size-cells
       From: Michael Ellerman <mpe@ellerman.id.au>
       Date: Tue, 26 Nov 2024 13:57:10 +1100
       Link: https://patch.msgid.link/20241126025710.591683-1-mpe@ellerman.id.au
```

If you have applied some patches and then reverted them, it is good to clean those out with `b4 ty -d <number>`.

To generate thanks for all commits in next:

```
$ git checkout next
$ b4 ty --dry-run -a
```

Or for all commits in the last 1 month:

```
$ git checkout next
$ b4 ty --dry-run -a --since=1.month
```

You can then check that all the thanks messages look good before sending.

You can use the `send-thanks` scripts from mpe's `misc-scripts` repo to send multiple thanks at once.

To use it with `git send-email` you can use a script like:

```
#!/bin/bash
 
git send-email --suppress-cc=self --confirm-never --to-cmd=true <other options> $@
```

Once the thanks messages have been successfully sent, you can clean up the `b4` state by doing:

```
$ rm *.thanks
$ b4 ty -a
$ rm *.thanks
```

## Recovering thanks files

Normally when you generate thanks for a message `b4` archives that patch and won't generate thanks for it again.

To get a message back:

```
$ cd ~/.local/share/b4
$ ls
# find the message file
# eg. v3_example_message.am.sent
# rename it to remove ".sent"
$ mv v3_example_message.am.sent v3_example_message.am
```