# Data Race
* 2 or more threads access the same memory
* at least 1 is a write
* the threads do not synchronize 
# Deadlock
* multiple mutexes
* if locked at the same time, they must be locked in the same order# ABA Problem
A compare-and-swap (CAS) checks that a value **is** the same, not that it **stayed** the same. If a value goes A → B → A between your read and your CAS, the CAS succeeds as if nothing happened, but the structure changed underneath you.
* No data race (everything is atomic) and no deadlock, but still wrong: a *value* check stood in for a *history* check.

**CAS recap:** `CAS(addr, expected, new)` atomically does "if `*addr == expected`, set `*addr = new` and succeed; else fail". Lock-free pattern: read → compute → CAS → retry on failure.

## Example: lock-free stack pop
```cpp
struct Node { int value; Node* next; };
std::atomic<Node*> top;

Node* pop() {
    Node* old_top = top.load();
    while (old_top) {
        Node* next = old_top->next;                         // (1) read next
        if (top.compare_exchange_weak(old_top, next))       // (2) CAS top: old_top → next
            return old_top;
    }
    return nullptr;
}
```

Stack: `top → A → B → C`

| Step | Thread 1 | Thread 2 | Stack |
| --- | --- | --- | --- |
| 1 | `pop`: reads `old_top = A`, `next = B`, **preempted** before CAS | | A → B → C |
| 2 | | `pop()` → removes A | B → C |
| 3 | | `pop()` → removes B, **frees B** | C |
| 4 | | `push(A)` (A reused, or its memory reallocated) | A → C |
| 5 | resumes: CAS(top, A → **B**). `top` is A, so it **succeeds** | | top → **B** (freed!) |

Result: use-after-free, and C is lost. A's address came back, but it no longer means the same state.

## Why it happens
**Memory reuse.** "Same address" is assumed to mean "same node, same contents". Allocators often reuse a just-freed block immediately, so this is common. In GC languages (Java) a node can't be recycled while a thread still references it, so pointer ABA mostly disappears.

## Fixes
1. **Tagged pointers (version counter):** CAS the pointer and a counter together; the counter increments on every change.
   ```cpp
   struct TaggedPtr { Node* ptr; uint64_t tag; };
   std::atomic<TaggedPtr> top;   // 128-bit CAS: CASP (Arm), CMPXCHG16B (x86)
   // pop: CAS({A,7} → {B,8}); after A→B→A the tag is 9, so {A,7} doesn't match
   ```
   * Packing trick: stash a small tag in the unused top 16 bits of a 64-bit pointer (48-bit VA) and use a normal 64-bit CAS. The tag can wrap, and Arm pointer authentication / memory tagging also use those bits.
   * Prevents the wrong CAS, but step (1) still reads `old_top->next` from possibly freed memory → nodes must come from a type-stable pool that's never returned to the OS.
2. **Safe memory reclamation (fixes the root cause):** never free a node someone might still be using.
   * **Hazard pointers:** a thread publishes "I'm using A" in a per-thread slot, then re-checks `top == A`. Before freeing, a thread scans all hazard slots and defers the free if A is listed. Precise, bounded garbage; costs a store + fence per access. C++26: `std::hazard_pointer`.
   * **Epoch-based reclamation (EBR):** threads announce entering/leaving critical sections in a global epoch; retired nodes are freed only after every thread has passed their retirement epoch. Very cheap reads, but one stalled thread blocks all reclamation. Linux **RCU** is the kernel version.
   * **Reference counting** (atomic `shared_ptr`): works, but a shared counter on every access scales poorly.
3. **LL/SC:** Arm `LDXR`/`STXR` fails if *any* write hit the location since the load, even one that wrote the same value back, so no ABA at the instruction level. But C++ `compare_exchange` is a value comparison, and Arm LSE `CAS` (used for scaling on Ampere cores) has value semantics again. Don't rely on it in portable code.

## 30-second answer
> ABA is when a CAS succeeds because a value went A→B→A, so the thread wrongly assumes nothing changed. Classic case: a lock-free stack pop where the top node is freed and its address reused; the CAS succeeds and the stack points at freed memory. Fixes: a version tag CAS'd together with the pointer, so a recycled address won't match; or safe memory reclamation (hazard pointers, epoch-based reclamation) so a node isn't freed while another thread might hold it. The second fixes the root cause, memory reuse.

Related: [[CS Fundamentals - Systems]]
