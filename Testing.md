Who/what/how testing gets done.

This is specifically referring to upstream testing, either linux-next or mainline depending on frequency.

For now the level of testing is unspecified, in some cases it's just boot testing, in other cases also running selftests, LTP etc.

| Family    | Platform | CPU    | Endian | Machine      | Whom    | Frequency |
| ------    | -------- | ---    | ------ | -------      | ----    | --------- |
| Book3S 64 | pseries  | P8     | Little | LPAR         | mpe     | Regularly |
| Book3S 64 | pseries  | P8     | Little | qemu         | mpe, GH | Daily     |
| Book3S 64 | pseries  | P9     | Little | qemu         | mpe, GH | Daily     |
| Book3S 64 | pseries  | P10    | Little | qemu         | mpe     | Daily     |
| Book3S 64 | pseries  | P8     | Big    | qemu         | mpe     | Daily     |
| Book3S 64 | pseries  | P9     | Big    | qemu         | mpe     | Daily     |
| Book3S 64 | pseries  | P10    | Big    | qemu         | mpe     | Daily     |
| Book3S 64 | powernv  | P8     | Little | qemu         | mpe, GH | Daily     |
| Book3S 64 | powernv  | P9     | Little | qemu         | mpe, GH | Daily     |
| Book3S 64 | powernv  | P10    | Little | qemu         | mpe     | Daily     |
| Book3S 64 | powernv  | P8     | Big    | qemu         | mpe     | Daily     |
| Book3S 64 | powernv  | P9     | Big    | qemu         | mpe     | Daily     |
| Book3S 64 | powernv  | P10    | Big    | qemu         | mpe     | Daily     |
| Book3S 64 | powernv  | P8     | Little | Tuleta       | mpe     | Regularly |
| Book3S 64 | powernv  | P9     | Little | Witherspoon  | mpe     | Regularly |
| Book3S 64 | pseries  | P6     | Big    | LPAR         | mpe     | Regularly |
| Book3S 64 | pseries  | P7     | Big    | LPAR         | mpe     | ~Regularly~ Broken |
| Book3S 64 | cell     | CBE    | Big    | QS22         | mpe     | ~Regularly~ Broken |
| Book3S 64 | powermac | G5     | Big    | G5 Quad      | mpe     | Weekly    |
| Book3S 64 | powermac | G5     | Big    | qemu mac99   | mpe, GH | Daily     |
| Book3S 64 | pasemi   | PA6T   | Big    | Electra?     | mpe     | Sporadic  |
| Book3E 64 | 85xx     | e6500  | Big    | T4240RDB     | mpe     | Regularly |
| Book3E 64 | 85xx     | e5500  | Big    | qemu ppce500 | mpe, GH | Daily     |
| PPC 85xx  | 85xx     | e500mc | Big    | qemu ppce500 | mpe, GH | Daily     |
| Book3S 32 | powermac | G4     | Big    | Mac Mini     | mpe     | Monthly   |
| Book3S 32 | powermac | 7400   | Big    | qemu mac99   | mpe, GH | Daily     |
| Book3S 32 | powermac | 740    | Big    | qemu g3beige | mpe     | Daily     |
| 44x       | Bamboo   | 440EP  | Big    | qemu bamboo  | mpe, GH | Daily     |
| Book3S 64 | cell     | CBE    | Big    | PS3          | Geoff   | Release?  |
| Book3S 32 | powermac | G4     | Big    | G4           | Erhard  | Release?  |
| Book3S 64 | powermac | G5     | Big    | G5           | Erhard  | Release?  |
| 44x       | FSP2     | 476FPE | Big    | FSP2         | Eddie James | Sporadic |
| 8xx       | MCR1G board | 866 | Big    | MCR1G board | chleroy | Release+Sporadic |
| 8xx       | CMPC885 board | 885 | Big  | CMPC885 board | chleroy | Release+Sporadic |
| Book3S 32 | CMPCPRO board | 8321E | Big | CMPCPRO board | chleroy | Release+Sporadic |
| Book3S 64 | pseries  | P10    | Little | LPAR         | Sachin     | Daily + |
| Book3S 64 | pseries  | P9     | Little | LPAR         | Sachin     | Daily +|
| Book3S 64 | pseries  | P8     | Little | LPAR         | Sachin     | Daily +|
| Book3S 64 | powernv  | P8     | Little | Tuleta       | Sachin     | Weekly +|





GH: Github actions ~as run by snowpatch~ and in linuxppc/linux-ci.

(+) Boot + tests. Test coverage based on [avocado-misc-tests](https://github.com/sacsant/avocado-misc-tests/tree/ci)
 - [P8 LPAR bucket](https://github.com/sacsant/tests/blob/master/config/tests/host/korg_P8_lpar.cfg)
 - [P9 LPAR bucket](https://github.com/sacsant/tests/blob/master/config/tests/host/korg_P9_lpar.cfg)
 - [P10 LPAR bucket](https://github.com/sacsant/tests/blob/master/config/tests/host/korg_P10_lpar.cfg)


Meaning of the Frequency:
 - Daily, every work day.
 - Regularly, a few times a week.
 - Weekly, once a week on average.
 - Release, tested at least once per release cycle.
 - Sporadic, no fixed schedule.