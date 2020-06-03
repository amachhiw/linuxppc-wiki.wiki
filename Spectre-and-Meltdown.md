Power 9 firmware feature flags
------------------------------

Extracted from [the hostboot source](https://raw.githubusercontent.com/open-power/hostboot/master/src/usr/hdat/hdatiplparms.H)

Feature                                   | DD ⩽ 2.1  |       |       | DD 2.2  |       |       | DD 2.3 |       |       |       |       | 
------------------------------------------|-----------|-------|-------|---------|-------|-------|--------|-------|-------|-------|-------|
**Risk level →**                          | **0**     | **1** | **2** | **0**   | **1** | **2** | **0**  | **1** | **2** | **4** | **5** | 
fw-bcctrl-serialized                      | -         | on    | -     | -       | on    | -     | -      | on    | -     | -     | -     | 
fw-branch-hints-honored                   | on        | on    | -     | on      | on    | -     | on     | on    | -     | -     | -     | 
fw-count-cache-disabled                   | on        | -     | -     | on      | -     | -     | on     | -     | -     | -     | -     | 
fw-count-cache-flush-bcctr2,0,0           | -         | -     | -     | -       | -     | -     | -      | -     | -     | on    | -     | 
fw-l1d-thread-split                       | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
fw-ltptr-serialized                       | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
inst-l1d-flush-ori30,30,0                 | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
inst-l1d-flush-trig2                      | -         | -     | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
inst-spec-barrier-ori31,31,0              | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
inst-thread-reconfig-control-trig0-1      | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
needs-count-cache-flush-on-context-switch | -         | -     | -     | -       | -     | -     | -      | -     | -     | on    | -     | 
needs-l1d-flush-msr-hv-1-to-0             | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
needs-l1d-flush-msr-pr-0-to-1             | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
needs-pmu-restricted                      | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
needs-spec-barrier-for-bound-checks       | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
speculation-policy-favor-security         | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
tm-suspend-mode                           | -         | -     | -     | on      | on    | on    | on     | on    | on    | on    | on    | 
user-mode-branch-speculation              | on        | -     | -     | -       | on    | -     | -      | on    | -     | -     | -     | 

Risk level | Description
-----------|-------------
0          | Full security
1          | User to kernel mitigations
2          | Performance (no security)
4          | Native DD2.3
5          | ????

There is some documentation on changing the risk level (aka. init level) on [the Raptor wiki](https://wiki.raptorcs.com/wiki/Configuring_Spectre_Protection_Level).