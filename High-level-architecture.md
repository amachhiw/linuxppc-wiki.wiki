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
## Bare metal / powernv with Ultravisor

```
+--------------------+
| CPU                |
|                    |                +---------------------------------------------------+
|--------------------|  CPU           |                                                   |
| User mode          |  instructions  |  SVM Guest userspace                              |
| HV=0 PR=1 S=1      |<---------------|                                                   |
|                    |                |                                                   |
|                    |                +---------------------------------------------------+
|                    |                   |                                            |     
|                    |                   | System calls, Interrupts        Hypervisor |     
|                    |                   |                                 Interrupts |     
|                    |                   v                                            |     
|--------------------|                +----------------------+                        v     
| Supervisor mode    |                |                      |                        |     
| HV=0 PR=0 S=1      |  CPU           |  Linux (Supervisor)  |                        |     
|                    |  instructions  |                      | Ultracalls             |     
|                    |<---------------|       pseries        |----->--------------o   |
|                    |                |                      |                    |   |
|                    |  Some          |         SVM          |                    |   |
|                    |  Interrupts    |                      |                    |   |
|                    |--------------->|                      |                    |   |
|                    |                +----------------------+                    |   |
|                    |                   |                |                       |   |
|                    |                   | RTAS calls     | Hypercalls (PAPR)     |   |
|                    |                   |                | Interrupts            |   |
|                    |                   v                v                       |   |
|                    |                +--------+          |                       |   |
|                    |  CPU           |        |          |                       |   |
|                    |  instructions  |  RTAS  |          |                       |   |
|                    |<---------------|        |          |                       |   |
|                    |                +--------+          |                       |   |
|                    |                   |                |                       |   |
|                    |                   o----------------o-------------------o   |   |
|                    |                                                        |   |   |
|--------------------|                                                        |   |   |
| Hypervisor user    |                                                        |   |   |
| HV=1 PR=1 S=0      |                +---------+                             |   |   |
|                    |  CPU           |         |  Unhandled hcalls           |   |   |
|                    |  instructions  |  Qemu   |<~~~~~~~~~~~~~~~o            |   |   |
|                    |<---------------|         |                $            |   |   |
|                    |                +---------+                $            |   |   |
|                    |                   |                       $            |   |   |
|                    |                   | System calls          $            |   |   |
|                    |                   | Interrupts            $            |   |   |
|                    |                   v                       $            |   |   |
|--------------------|                +--------------------------$-------+    |   |   |
| Hypervisor mode    |                |                          $       |    |   |   |
| HV=1 PR=0 S=0      |  CPU           |  Linux (Hypervisor)  +-------+   |    |   |   |
|                    |  instructions  |                      |       |   |    |   |   |
|                    |<---------------|  powernv             |  KVM  |   |    |   |   |
|                    |                |                      |       |   |    |   |   |
|                    |  Interrupts    |                      +-------+   |    |   |   |
|                    |--------------->|                                  |    |   |   |
|                    |                +----------------------------------+    |   |   |
|                    |                   |             |        ^             |   |   |
|                    |                   | OPAL calls  |        | Reflected   |   |   |
|                    |                   |             |        | Hypercalls  |   |   |
|                    |                   v             |        | and         |   |   |
|                    |                +-----------+    |        | Explicit    |   |   |
|                    |  CPU           |           |    |        | Hypercalls  |   |   |
|                    |  instructions  |  skiboot  |    |        | and         |   |   |
|                    |<---------------|           |    |        | Interrupts  |   |   |
|                    |                +-----------+    |        |             |   |   |
|                    |                   |             |        |             |   |   |
|                    |                   | Ultracalls  |        |             |   |   |                   
|                    |                   |             |        |             |   |   |
|                    |                   |  Ultracalls |        |             |   |   |
|                    |                   |             |        |             |   |   |
|                    |                   v             v        |             v   v   v
|--------------------|                +--------------------------------------------------+
| Ultravisor mode    |                |                                                  |
| HV=1 PR=0 S=1      |  CPU           |  Ultravisor                                      |
|                    |  instructions  |                                                  |
|                    |<---------------|                                                  |
|                    |                |                                                  |
|                    |  Interrupts    |                                                  |
|                    |--------------->|                                                  |
+--------------------+                +--------------------------------------------------+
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