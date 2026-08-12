# RISC-V-Kernel-Copy-on-Write-COW-Subsystem

# RISC-V xv6 Copy-on-Write (COW) Subsystem

A memory-efficient Copy-on-Write (COW) fork implementation for the RISC-V xv6 operating system. Standard xv6 duplicates all physical memory pages during `fork()`, resulting in unnecessary allocation overhead. This implementation defers physical memory allocation until a process attempts to write to a shared page.

---

## Repository Scope

This repository tracks only the kernel files modified to implement the COW subsystem:
* `kernel/kalloc.c` — Physical memory reference management.
* `kernel/vm.c` — Virtual memory page sharing, kernel-write handling, and page-table traversal.
* `kernel/trap.c` — Trap handler for store page faults.
* `kernel/riscv.h` — Page Table Entry (PTE) flag definitions.
* `kernel/defs.h` — Global kernel function declarations.

*Note: Unmodified xv6 boilerplate and auto-generated build binaries are excluded to maintain a clean git history.*

---

## Subsystem Architecture & Implementation Details

### 1. Physical Page Reference Counting
* **Files:** `kernel/kalloc.c`, `kernel/defs.h`
* Maintained a `refcount[]` array indexed by physical page number (`pa / PGSIZE`).
* Set initial reference count to `1` upon page allocation in `kalloc()`.
* Added `incref()` to increment the reference count when multiple processes share a physical page during `fork()`.
* Modified `kfree()` to decrement `refcount[]` and defer actual memory deallocation until the count reaches zero.

### 2. Deferred Allocation on Fork
* **File:** `kernel/vm.c`
* Modified `uvmcopy()` to map child virtual memory directly to the parent's existing physical pages instead of allocating new physical pages.
* Cleared the write flag (`PTE_W`) and enabled the `PTE_COW` bit on shared page table entries for both parent and child processes.

### 3. Store Page-Fault Trap Handling
* **Files:** `kernel/trap.c`, `kernel/riscv.h`
* Defined `PTE_COW` using the Eighth software bit (`1L << 8`) in `riscv.h`.
* Handled store page faults (`scause == 15`) in `usertrap()`:
  * Verified if the faulting virtual address has `PTE_COW` set.
  * Allocated a new physical page via `kalloc()`, copied the shared contents using `memmove()`, and mapped it with `PTE_W` enabled and `PTE_COW` cleared.
  * Flushed TLB entries using `sfence_vma()` and decremented the original physical page's reference count.

### 4. Kernel-Level Write Support
* **File:** `kernel/vm.c`
* Updated `copyout()` to handle writes to COW pages during system calls (such as `read()`).
* Ensures system calls dynamically duplicate COW pages into private writeable memory without causing kernel panics or unhandled traps.

---

## Verification & Test Results

Validated using the xv6 test suite:

```text
$ cowtest
simple: ok
simple: ok
three: ok
file: ok
forkfork: ok
ALL COW TESTS PASSED

$ usertests -q
usertests starting
test copyin: OK
test copyout: OK
test textwrite: OK
test pgbug: OK
test sbrkbugs: OK
ALL TESTS PASSED
