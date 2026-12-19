# Liveness Analysis Practice

A worked practice problem: use/def, the backward iteration, live sets per instruction, MAXLIVE, the interference graph, and choosing what to spill.

Related: [[Dataflow Analyses]], [[Reaching Definitions Practice]], [[Register Allocation]], [[Chaiten-Briggs]], [[Compiler & Graph Fundamentals]]

---

## Problem

```
          ┌──────────────────┐
          │ B1               │
          │ 1: a = input()   │
          │ 2: b = 0         │
          └────────┬─────────┘
                   ▼
          ┌──────────────────┐◄──────────────┐
          │ B2               │               │
          │ 3: c = a * 2     │               │
          │ 4: if (c > b)    │               │
          └───┬──────────┬───┘               │
           T  ▼          ▼  F                │
   ┌──────────────┐  ┌──────────────┐        │
   │ B3           │  │ B4           │        │
   │ 5: b = b + c │  │ 7: d = a + 1 │        │
   │ 6: d = b - 1 │  │              │        │
   └──────┬───────┘  └──────┬───────┘        │
          └───────┬─────────┘                │
                  ▼                          │
          ┌──────────────────┐               │
          │ B5               │───────────────┘ (back edge)
          │ 8: a = d * 2     │
          │ 9: if (a < 100)  │
          └────────┬─────────┘
                   ▼  (exit)
          ┌──────────────────┐
          │ B6               │
          │ 10: return b     │
          └──────────────────┘
```

Edges: B1→B2, B2→B3, B2→B4, B3→B5, B4→B5, B5→B2, B5→B6.

### Tasks
1. **use and def.** For each block, write:
   - `use(B)`: variables read *before* any write to them in B (upward-exposed uses),
   - `def(B)`: variables written in B.

   Watch for variables a block both writes and reads, such as `c` in B2, `b` in B3 and `a` in B5. The order inside the block decides which set they go in.
2. **Equations.**
   - Write the transfer function and the meet operator.
   - Is this a forward or a backward analysis? Must or may?
   - What starting value do you use, and what's the boundary condition at B6?
3. **Iterate.**
   - Pick a good block visiting order for a backward problem and say why.
   - Fill in `IN` and `OUT` for each pass until nothing changes.
   - How many passes does it take?
4. **Live ranges inside blocks.** Walk backward through each block and write the live set *after* each instruction 1–10.
   - What's **MAXLIVE**, and at which point does it occur?
5. **Interference graph.**
   - Use Chaitin's rule: at each definition of x, add an edge from x to every *other* variable that's live just after that instruction.
   - Draw the graph over {a, b, c, d}.
   - What is its chromatic number? Does it equal MAXLIVE?
   - Which pairs could share a register?
6. **Tricky questions.**
   - (a) `a ∈ OUT(B2)`. Is `a` live along the edge B2→B3? What does that tell you about `OUT(B)` versus liveness on individual edges?
   - (b) Is any assignment dead?
   - (c) Suppose you have only **2 registers**. Why doesn't spilling `c` help? Which variable would you spill instead, and where do the stores and reloads go?

Hint for task 3: for a backward problem the back edge runs the other way. Watch which block's `OUT` picks up new information on the second pass, and whether that changes its `IN`.

---

## Solution

### 1. use and def

Scan each block **top to bottom**. A read goes in `use` only if the block hasn't already written that variable earlier.

| Block | Instructions | use (upward-exposed) | def | Reasoning |
|---|---|---|---|---|
| B1 | `a = input(); b = 0` | ∅ | {a, b} | nothing is read |
| B2 | `c = a*2; if (c > b)` | {a, b} | {c} | `c` is written at 3 before it's read at 4, so it's **not** in use |
| B3 | `b = b + c; d = b - 1` | {b, c} | {b, d} | `b` is read at 5 *before* it's overwritten, so b is in **both** sets |
| B4 | `d = a + 1` | {a} | {d} | |
| B5 | `a = d*2; if (a < 100)` | {d} | {a} | `a` is written at 8 before it's read at 9, so it's not in use |
| B6 | `return b` | {b} | ∅ | |

The key cases: in B3 the read of b happens first, so b is upward-exposed. In B2 and B5 the write happens first, so the read is satisfied locally.

### 2. Equations

```
IN(B)  = use(B) ∪ (OUT(B) − def(B))     transfer function, runs backward through the block
OUT(B) = ∪ IN(S) over successors S       meet operator = union
```
- **Backward:** liveness depends on future uses.
- **May:** a variable is live if *some* path leads to a use, so the meet is union.
- **Start:** every `IN` = ∅.
- **Boundary:** `OUT(B6)` = ∅. Nothing is live after the return, because `b` is used by the return itself, so that use is in use(B6).

### 3. Iteration

**Order:** for a backward problem, visit blocks in **postorder of the CFG** (the reverse of RPO): B6, B5, B4, B3, B2, B1. That way each block's successors are usually done before it, which is the mirror image of using RPO for forward problems.

Successors: B1→{B2}, B2→{B3, B4}, B3→{B5}, B4→{B5}, B5→{B2, B6}, B6→∅.

#### Pass 1
| Block | OUT = ∪ IN(succ) | − def | ∪ use = IN |
|---|---|---|---|
| B6 | ∅ | ∅ | **{b}** |
| B5 | IN2 ∪ IN6 = ∅ ∪ {b} = {b} | {b} | {d} ∪ {b} = **{b, d}** |
| B4 | IN5 = {b, d} | {b} | {a} ∪ {b} = **{a, b}** |
| B3 | IN5 = {b, d} | ∅ | **{b, c}** |
| B2 | IN3 ∪ IN4 = {a, b, c} | {a, b} | **{a, b}** |
| B1 | IN2 = {a, b} | ∅ | **∅** |

In pass 1, `IN(B2)` was still ∅ when B5 was evaluated: the back edge hasn't contributed anything yet.

#### Pass 2
| Block | OUT | IN | Changed? |
|---|---|---|---|
| B6 | ∅ | {b} | no |
| B5 | IN2 ∪ IN6 = **{a, b}** ∪ {b} = {a, b} | {d} ∪ ({a, b} − {a}) = {b, d} | OUT changed, **IN did not**. B5 redefines `a`, so the new `a` stops there. |
| B4 | {b, d} | {a, b} | no |
| B3 | {b, d} | {b, c} | no |
| B2 | {a, b, c} | {a, b} | no |
| B1 | {a, b} | ∅ | no |

No `IN` changed, so the analysis has converged: **2 passes** (one that changes things, one that confirms). That's fewer than the 3 passes in [[Reaching Definitions Practice]], because the only new fact crossing the back edge, `a`, is killed straight away by B5's definition of `a`.

#### Final solution
| Block | IN | OUT |
|---|---|---|
| B1 | ∅ | {a, b} |
| B2 | {a, b} | {a, b, c} |
| B3 | {b, c} | {b, d} |
| B4 | {a, b} | {b, d} |
| B5 | {b, d} | {a, b} |
| B6 | {b} | ∅ |

Sanity check: `IN(B1)` = ∅ means no variable is read before it's written. If a variable showed up live at entry, it would be possibly uninitialized, which is exactly how compilers produce that warning.

### 4. Live sets inside blocks

Start from `OUT(B)` and walk backward. At each instruction, `live_before = (live_after − def) ∪ uses`.

| # | Instruction | Live **after** | Live before |
|---|---|---|---|
| 1 | `a = input()` | {a} | ∅ |
| 2 | `b = 0` | {a, b} | {a} |
| 3 | `c = a * 2` | **{a, b, c}** | {a, b} |
| 4 | `if (c > b)` | {a, b, c} (= OUT(B2)) | {a, b, c} |
| 5 | `b = b + c` | {b} | {b, c} |
| 6 | `d = b - 1` | {b, d} | {b} |
| 7 | `d = a + 1` | {b, d} | {a, b} |
| 8 | `a = d * 2` | {a, b} | {b, d} |
| 9 | `if (a < 100)` | {a, b} (= OUT(B5)) | {a, b} |
| 10 | `return b` | ∅ | {b} |

**MAXLIVE = 3**, just after instruction 3 and through instruction 4 (`{a, b, c}`). At least 3 registers are needed to avoid spilling.

Why is `a` live there? Not for B2 itself, which has finished using it, and not for B3. It's live because the **F path to B4** reads it at 7.

### 5. Interference graph

Chaitin's rule: at each definition of x, add x–y for every other y in that instruction's live-after set.

| # | Defines | Live after | Edges added |
|---|---|---|---|
| 1 | a | {a} | none |
| 2 | b | {a, b} | **a–b** |
| 3 | c | {a, b, c} | **c–a, c–b** |
| 5 | b | {b} | none (c dies here, so b can reuse c's register) |
| 6 | d | {b, d} | **d–b** |
| 7 | d | {b, d} | d–b (already there) |
| 8 | a | {a, b} | a–b (already there) |

```
      a ─── b ─── d
       \   /
        \ /
         c
```
Edges: a–b, a–c, b–c, b–d. Degrees: a = 2, b = 3, c = 2, d = 1.

- {a, b, c} is a **triangle**, so at least 3 colors are needed. 3 colors are enough: d only conflicts with b.
- **Chromatic number = 3 = MAXLIVE.** They're equal here, and they always are for chordal graphs such as interference graphs from strict SSA. This graph is chordal: its only cycle is the triangle.
- **Pairs that can share a register** (no edge between them): **a & d** and **c & d**.
  - One valid assignment: a = R1, b = R2, c = R3, d = R1.
  - Another: d = R3, which means instruction 5's result b and d never overlap with c, since c dies at 5.

### 6. Tricky questions

**(a) Is `a` live on the edge B2→B3? No.**
- `IN(B3)` = {b, c} doesn't contain `a`. `a` is in `OUT(B2)` only because B4 needs it.
- `OUT(B)` is the **union over all successor edges**. Liveness on a specific edge B→S is `IN(S)`.
- Why it matters: when you split a critical edge, place spill code, or sink an instruction onto one path, you look at per-edge liveness. Placing a reload of `a` on just the B4 path depends on this.

**(b) Is any assignment dead? No.**
- An assignment `x = …` is dead if x isn't in the live set right after it. Check each one:
  - 1: a ∈ {a}
  - 2: b ∈ {a, b}
  - 3: c ∈ {a, b, c}
  - 5: b ∈ {b}
  - 6: d ∈ {b, d}
  - 7: d ∈ {b, d}
  - 8: a ∈ {a, b}
- All are live. If instruction 10 returned `c`, then 6 and 7 would still be live (8 uses d), but you'd have to re-check everything. That's how liveness-based DCE works, and why it iterates.

**(c) With only 2 registers:**

**Why spilling `c` doesn't help:** spilling inserts a store right after `c`'s definition at 3. At that instant `a`, `b` and the newly computed `c` are all still in registers, so pressure is still 3. Spilling only helps a variable that is **live through** the high-pressure point *without being used there*. `c` is defined at that point, so it's in the worst possible position.

**Why spilling `b` doesn't help either:** b has the highest degree, so a naive degree-based heuristic would pick it. But `b` is *used* at 4 (`c > b`), so you'd reload it right there, and at 4 you'd have `a` (needed by B4), `c` and the reloaded `b`: still 3.

**Spill `a`.** It's live across instructions 3–4 only to serve B4.
```
B1:  1: a = input();  store a → [slot]      ; a dies after the store
     2: b = 0                                ; live {b}
B2:     t = load [slot]                      ; live {t, b}
     3: c = t * 2                            ; t dies here, c takes its register → {b, c}
     4: if (c > b)                           ; {b, c}   ← pressure 2 ✓
B3:  5: b = b + c ;  6: d = b - 1            ; ≤ 2
B4:     u = load [slot]                      ; {u, b}
     7: d = u + 1                            ; {b, d}
B5:  8: a = d * 2;   store a → [slot]        ; keep a in a register for 9 → {a, b}
     9: if (a < 100)                         ; {a, b}
```
MAXLIVE is now **2**. Each original live range of `a` was split into short pieces: def → store, and load → use.

The cost is 2 stores and 2 loads per iteration, so a real allocator compares spill cost (loads and stores, weighted by loop depth) against the benefit. That's Chaitin-Briggs's `spill cost / degree` heuristic. This example shows why that heuristic is only a heuristic: the right candidate depends on *where* each variable is used, not just how many conflicts it has. That's also why modern allocators split live ranges (LLVM's greedy allocator) instead of spilling a whole variable.

---

## What to take away

1. **Upward-exposed use is about order inside a block:** read before write goes in `use`, write before read doesn't (B3 compared with B2 and B5).
2. **It's backward, with union as the meet, iterated in postorder.** A fact crossing the back edge can be killed immediately (here `a` in B5), which is why this converged faster than reaching definitions.
3. **`OUT(B)` merges all successors.** For per-edge decisions such as spill placement, use the successor's `IN`.
4. **MAXLIVE gives a lower bound on registers. Interference plus coloring gives the assignment.** They're equal for chordal (SSA) graphs.
5. **The spill candidate is a variable that's live through the pressure point but not used there.** The same idea applies to ML memory planning: a tensor kept alive for a later consumer, like `a` kept for B4, is the one to evict and recompute, or offload and reload.
