Some attempts to layout the main components found in Power systems and how they relate to each other.

# IBM server platforms

## Bare metal / powernv

```
+--------------------+
| CPU                |
|                    |                +----------------------------------------------------+
|--------------------|  CPU           |                                                    |
| User mode          |  instructions  |   Guest userspace                                  |
| HV=0 PR=1          |<---------------|                                                    |
|                    |                |                                                    |
|                    |                +----------------------------------------------------+
|                    |                   |                                      |
|                    |                   | System calls, Interrupts             | Hypervisor
|                    |                   |                                      | Interrupts
|                    |                   v                                      |
|--------------------|                +----------------------+                  |
| Supervisor mode    |                |                      |                  |
| HV=0 PR=0          |  CPU           |  Linux (Supervisor)  |                  |
|                    |  instructions  |                      |                  |
|                    |<---------------|       pseries        |                  |
|                    |                |                      |                  |
|                    |  Some          |                      |                  |
|                    |  Interrupts    |                      |                  |
|                    |--------------->|                      |                  |
|                    |                +----------------------+                  |
|                    |                   |                |                     |
|                    |                   | RTAS calls     | Hypercalls (PAPR)   |
|                    |                   |                | Interrupts          |
|                    |                   v                |                     |
|                    |                +--------+          |                     |
|                    |  CPU           |        |          |                     |
|                    |  instructions  |  RTAS  |          |                     |
|                    |<---------------|        |          |                     |
|                    |                +--------+          |                     |
|                    |                   |                |                     |
|                    |                   o----------------o                     |
|                    |                                    |                     |
|--------------------|                                    |                     |
| Hypervisor user    |                                    |                     |
| HV=1 PR=1          |                +---------+         |                     |
|                    |  CPU           |         |         |                     |
|                    |  instructions  |  Qemu   |         |                     |
|                    |<---------------|         |         |                     |
|                    |                +---------+         |                     |
|                    |                   |                |                     |
|                    |                   | System calls   |                     |
|                    |                   | Interrupts     |                     |
|                    |                   v                v                     v
|--------------------|                +--------------------------------------------+
| Hypervisor mode    |                |                                            |
| HV=1 PR=0          |  CPU           |  Linux (Hypervisor)   +-------+            |
|                    |  instructions  |                       |       |            |
|                    |<---------------|  powernv              |  KVM  |            |
|                    |                |                       |       |            |
|                    |  Interrupts    |                       +-------+            |
|                    |--------------->|                                            |
|                    |                +--------------------------------------------+
|                    |                   |
|                    |                   | OPAL calls
|                    |                   |
|                    |                   v
|                    |                +-----------+
|                    |  CPU           |           |
|                    |  instructions  |  skiboot  |
|                    |<---------------|           |
+--------------------+                +-----------+
```

## PowerVM / phyp

```
+--------------------+
| CPU                |
|                    |                +----------------------------------------------------+
|--------------------|  CPU           |                                                    |
| User mode          |  instructions  |   Guest userspace                                  |
| HV=0 PR=1          |<---------------|                                                    |
|                    |                |                                                    |
|                    |                +----------------------------------------------------+
|                    |                   |                                      |
|                    |                   | System calls, Interrupts             | Hypervisor 
|                    |                   |                                      | Interrupts
|                    |                   v                                      |
|--------------------|                +----------------------+                  |
| Supervisor mode    |                |                      |                  |
| HV=0 PR=0          |  CPU           |  Linux (Supervisor)  |                  |
|                    |  instructions  |                      |                  |
|                    |<---------------|       pseries        |                  |
|                    |                |                      |                  |
|                    |  Some          |                      |                  |
|                    |  Interrupts    |                      |                  |
|                    |--------------->|                      |                  |
|                    |                +----------------------+                  |
|                    |                   |                |                     |
|                    |                   | RTAS calls     | Hypercalls (PAPR)   |
|                    |                   |                | Interrupts          |
|                    |                   v                |                     |
|                    |                +--------+          |                     |
|                    |  CPU           |        |          |                     |
|                    |  instructions  |  RTAS  |          |                     |
|                    |<---------------|        |          |                     |
|                    |                +--------+          |                     |
|                    |                   |                |                     |
|                    |                   o----------------o                     |
|                    |                                    |                     |
|                    |                                    v                     v
|--------------------|                +--------------------------------------------+
| Hypervisor mode    |                |                                            |
| HV=1 PR=0          |  CPU           |  PowerVM (Hypervisor)                      |
|                    |  instructions  |                                            |
|                    |<---------------|                                            |
|                    |                |                                            |
|                    |  Interrupts    |                                            |
|                    |--------------->|                                            |
|                    |                |                                            |
+--------------------+                +--------------------------------------------+
```