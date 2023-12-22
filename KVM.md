# Nested KVM v1
```mermaid
sequenceDiagram
    L0->>L1: Run kvmppc_vcpu_run_hv/kvmhv_run_single_vcpu
    L1->>L2: Run kvmppc_vcpu_run_hv/kvmhv_run_single_vcpu/kvmhv_vcpu_entry_p9_nested
    L2->>L2: Try to start a L3 guest using H_ENTER_NESTED for L3
    L2->>L0: Hcalls will got to L0 resulting in L0 vcpu kvm exit.
    L0->>L0: kvmppc_handle_nested_exit
    L0->>L1: return of H_ENTER_NESTED hcall
    L1->>L1: kvmhv_vcpu_entry_p9_nested return
    L1->>L1: kvmppc_handle_exit_hv/BOOK3S_INTERRUPT_SYSCALL
    L1->>L1: kvmppc_pseries_do_hcall
    L1->>L1: now run enter nested hcall for an L3 entry
    L1->>L1: kvmhv_p9_guest_entry
    L1->>L0: H_ENTER_NESTED_HCALL for L3
    L0->>L3: L3 entry
```