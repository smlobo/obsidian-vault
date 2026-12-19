# Dataflow Analyses

Every classic dataflow analysis is the same framework with different choices: **direction**, **lattice of facts**, **meet** at joins, **transfer function** per block, **boundary** value, and **initial** value. This note lists the common analyses with all of those filled in.

Related: [[Dominance Trees and Frontiers]], [[Register Allocation]], [[Chaiten-Briggs]], [[Kahn's Algorithm]], [[Compiler Graph Types]], [[LLVM Analysis Passes]], [[Compiler & Graph Fundamentals]]

---

## The framework

| Piece | Forward analysis | Backward analysis |
| --- | --- | --- |
| Facts flow | Along CFG edges, from entry | Against CFG edges, from exit |
| Transfer | OUT[B] = f_B(IN[B]) | IN[B] = f_B(OUT[B]) |
| Meet | IN[B] = ⋀ OUT[P] over predecessors P | OUT[B] = ⋀ IN[S] over successors S |
| Boundary | OUT[entry] (or IN[entry]) | IN[exit] (or OUT[exit]) |
| Good visiting order | Reverse postorder | Postorder (= RPO of the reversed CFG) |

- **May vs must.** *May* analyses (a fact holds on **some** path) meet with **∪** and start every block at **∅**. *Must* analyses (a fact holds on **every** path) meet with **∩** and start every block at **U** (the universal set), so the first meet isn't forced to ∅ by unvisited predecessors.
- **Gen/kill form.** Bit-vector analyses have transfer functions of the form **f(X) = gen ∪ (X − kill)**. They're monotone and distributive, so the iterative solution equals the meet-over-all-paths answer.
- **Composing statements into a block.** For forward statements s1 then s2: gen_B = gen₂ ∪ (gen₁ − kill₂), kill_B = kill₁ ∪ kill₂. (Backward: same with the order reversed.)
- **Termination:** finite-height lattice + monotone transfer functions + start at one end. Each fact changes at most *height* times. In RPO, bit-vector problems converge in about loop depth + 2 passes.
- **Non-separable analyses** (constant propagation, faint variables, points-to) don't fit gen/kill: the effect of a statement depends on the incoming facts. They're still monotone, but usually not distributive, so the iterative answer can be less precise than meet-over-all-paths.

---

## Summary table

| # | Analysis | Direction | May/Must | Meet | Facts (domain) | Transfer f_B | Boundary | Init |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Reaching definitions | Forward | May | ∪ | Definition sites | gen ∪ (IN − kill) | OUT[entry] = ∅ | ∅ |
| 2 | Live variables | Backward | May | ∪ | Variables | use ∪ (OUT − def) | IN[exit] = ∅ | ∅ |
| 3 | Available expressions | Forward | Must | ∩ | Expressions | e_gen ∪ (IN − e_kill) | OUT[entry] = ∅ | U |
| 4 | Very busy / anticipated expressions | Backward | Must | ∩ | Expressions | e_use ∪ (OUT − e_kill) | IN[exit] = ∅ | U |
| 5 | Available copies (copy propagation) | Forward | Must | ∩ | Copies `x = y` | c_gen ∪ (IN − c_kill) | OUT[entry] = ∅ | U |
| 6 | Reaching / upward-exposed uses | Backward | May | ∪ | Use sites | up_use ∪ (OUT − kill) | IN[exit] = ∅ | ∅ |
| 7 | Definite assignment | Forward | Must | ∩ | Variables | def ∪ IN | OUT[entry] = ∅ (or params) | U |
| 8 | Possibly uninitialized | Forward | May | ∪ | Variables | IN − def | OUT[entry] = all locals | ∅ |
| 9 | Dominators | Forward | Must | ∩ | Blocks | {B} ∪ IN | OUT[entry] = {entry} | all blocks |
| 10 | Post-dominators | Backward | Must | ∩ | Blocks | {B} ∪ OUT | IN[exit] = {exit} | all blocks |
| 11 | Constant propagation | Forward | Must | Per-variable lattice meet | Var → {⊤, c, ⊥} | Evaluate statements (non-separable) | Params = ⊥ | ⊤ |
| 12 | SCCP | Forward | Must | Lattice meet, executable edges only | SSA value → {⊤, c, ⊥} + edge reachability | Evaluate, mark edges | Entry edge executable | ⊤, edges unexecutable |
| 13 | Faint / strongly live variables | Backward | May | ∪ | Variables | Non-separable (see below) | IN[exit] = ∅ | ∅ |
| 14 | Interval / range analysis | Forward | Must-ish | Interval hull | Var → [lo, hi] | Interval arithmetic + widening | Params = [−∞, +∞] | ⊥ (empty) |
| 15 | Points-to (flow-sensitive) | Forward | May | ∪ | Pointer → set of locations | Strong / weak updates | Params = unknown | ∅ |
| 16 | Nullness | Forward | Must (non-null) | Lattice meet | Var → {null, nonnull, maybe} | Assignments + branch refinement | Params = maybe | ⊤ |
| 17 | Taint | Forward | May | ∪ | Tainted variables | Propagate through operations | Sources tainted | ∅ |
| 18–21 | Lazy code motion (PRE) | Mixed | — | — | Expressions | Four passes (see below) | — | — |

---

## 1. Reaching definitions
**Question:** which definitions (assignment sites) may reach this point without being overwritten?
- **Direction:** forward, may, meet ∪.
- **gen[B]:** definitions in B that reach B's end (the last definition of each variable in B: "downward-exposed").
- **kill[B]:** all *other* definitions, anywhere in the program, of variables that B assigns.
- **Transfer:** OUT[B] = gen[B] ∪ (IN[B] − kill[B])
- **Meet:** IN[B] = ∪ OUT[P]
- **Boundary/init:** OUT[entry] = ∅; OUT[B] = ∅.
- **Uses:** use-def chains, constant propagation without SSA, loop-invariance checks. SSA makes it unnecessary (each use has one definition).

```
B1: d1: x = 5          IN(B2) = {d1}
B2: d2: x = 7          gen = {d2, d3}, kill = {d1}
    d3: y = x          OUT(B2) = {d2, d3}
```

## 2. Live variables (liveness)
**Question:** is the current value of v possibly used later? (Some path reaches a use of v without a redefinition.)
- **Direction:** backward, may, meet ∪.
- **use[B]:** variables used in B before any definition in B (upward-exposed uses).
- **def[B]:** variables defined in B before any use in B.
- **Transfer:** IN[B] = use[B] ∪ (OUT[B] − def[B])
- **Meet:** OUT[B] = ∪ IN[S]
- **Boundary/init:** IN[exit] = ∅ (or the globals/return values live at exit); IN[B] = ∅.
- **Uses:** register allocation (interference), DCE, buffer lifetimes in memory planning, pruned SSA.

## 3. Available expressions
**Question:** has expression `a op b` been computed on **every** path to here, with neither operand redefined since?
- **Direction:** forward, must, meet ∩.
- **e_gen[B]:** expressions computed in B whose operands aren't redefined later in B.
- **e_kill[B]:** all expressions with an operand that B defines (unless recomputed afterward in B).
- **Transfer:** OUT[B] = e_gen[B] ∪ (IN[B] − e_kill[B])
- **Meet:** IN[B] = ∩ OUT[P]
- **Boundary/init:** OUT[entry] = ∅; OUT[B] = U (all expressions).
- **Uses:** global common subexpression elimination.

## 4. Very busy (anticipated) expressions
**Question:** will `a op b` be evaluated on **every** path from here before either operand changes?
- **Direction:** backward, must, meet ∩.
- **e_use[B]:** expressions evaluated in B before any operand is redefined in B (upward-exposed).
- **e_kill[B]:** expressions with an operand defined in B.
- **Transfer:** IN[B] = e_use[B] ∪ (OUT[B] − e_kill[B])
- **Meet:** OUT[B] = ∩ IN[S]
- **Boundary/init:** IN[exit] = ∅; IN[B] = U.
- **Uses:** code hoisting (compute once, earlier, to save code size); the first pass of lazy code motion.

## 5. Available copies (copy propagation)
**Question:** does copy `x = y` hold on every path to here (neither x nor y reassigned since)?
- **Direction:** forward, must, meet ∩.
- **c_gen[B]:** copies `x = y` in B with neither x nor y assigned later in B.
- **c_kill[B]:** copies anywhere that involve a variable (either side) assigned in B.
- **Transfer:** OUT[B] = c_gen[B] ∪ (IN[B] − c_kill[B])
- **Meet:** IN[B] = ∩ OUT[P]
- **Boundary/init:** OUT[entry] = ∅; OUT[B] = U.
- **Uses:** replace uses of x with y; the copy then often becomes dead (DCE). With SSA, copies are folded directly.

## 6. Reaching (upward-exposed) uses
**Question:** which uses may read the value defined here? (The reverse of reaching definitions.)
- **Direction:** backward, may, meet ∪.
- **up_use[B]:** use sites in B not preceded by a definition of the same variable in B.
- **kill[B]:** all use sites of variables defined in B.
- **Transfer:** IN[B] = up_use[B] ∪ (OUT[B] − kill[B])
- **Meet:** OUT[B] = ∪ IN[S]
- **Boundary/init:** IN[exit] = ∅; ∅.
- **Uses:** def-use chains (pre-SSA), dead-store detection (a definition reaching no use is dead).

## 7. Definite assignment
**Question:** is v assigned on **every** path to here? (Java/C# require this before a read.)
- **Direction:** forward, must, meet ∩.
- **def[B]:** variables assigned in B.
- **Transfer:** OUT[B] = def[B] ∪ IN[B]
- **Meet:** IN[B] = ∩ OUT[P]
- **Boundary/init:** OUT[entry] = ∅ (or the parameters); OUT[B] = U.
- **Uses:** compile errors for reads before assignment.

## 8. Possibly uninitialized variables
**Question:** might v be uninitialized here (some path from entry with no assignment)?
- **Direction:** forward, may, meet ∪.
- **Transfer:** OUT[B] = IN[B] − def[B]
- **Meet:** IN[B] = ∪ OUT[P]
- **Boundary/init:** OUT[entry] = all locals; ∅.
- **Uses:** "may be used uninitialized" warnings. It's the complement of #7.

## 9. Dominators
**Question:** which blocks are on **every** path from entry to B?
- **Direction:** forward, must, meet ∩.
- **Transfer:** OUT[B] = {B} ∪ IN[B]
- **Meet:** IN[B] = ∩ OUT[P]
- **Boundary/init:** OUT[entry] = {entry}; OUT[B] = all blocks.
- **In practice:** Cooper-Harvey-Kennedy stores the same solution as an idom tree; Lengauer-Tarjan is near-linear. See [[Dominance Trees and Frontiers]].
- **Uses:** SSA (φ at dominance frontiers), natural loops, code-motion legality.

## 10. Post-dominators
**Question:** which blocks are on every path from B to exit?
- **Direction:** backward, must, meet ∩.
- **Transfer:** IN[B] = {B} ∪ OUT[B]
- **Meet:** OUT[B] = ∩ IN[S]
- **Boundary/init:** IN[exit] = {exit} (add a virtual exit if there are several); IN[B] = all blocks.
- **Uses:** control dependence (program dependence graph), aggressive DCE, single-exit regions.

## 11. Constant propagation
**Question:** does variable v hold the same known constant on every path to here?
- **Direction:** forward, must; **not** gen/kill and **not distributive**.
- **Lattice per variable:** ⊤ (undefined / no info yet) → constant c → ⊥ (not a constant). Height 3.
- **Meet:** ⊤ ⊓ x = x; c ⊓ c = c; c₁ ⊓ c₂ = ⊥ (c₁ ≠ c₂); x ⊓ ⊥ = ⊥. Applied per variable.
- **Transfer per statement** (other variables unchanged):
  - `x = c` → x := c
  - `x = y op z` → if y or z is ⊥: x := ⊥; else if y or z is ⊤: x := ⊤; else x := eval(y op z)
  - `x = load / call / input` → x := ⊥
- **Boundary/init:** parameters and globals = ⊥ at entry; everything else ⊤.
- **Why not distributive:** `x = a + b` after a merge of (a=1, b=2) and (a=2, b=1): each path gives 3, but after the meet a = ⊥ and b = ⊥, so x = ⊥.

## 12. Sparse conditional constant propagation (SCCP)
Constant propagation on SSA, combined with unreachable-code detection (Wegman & Zadeck).
- **Two worklists:** CFG edges (which edges are executable) and SSA edges (def → use).
- **Transfer:** evaluate each instruction with the #11 rules once its block is reachable. A **φ** meets only the operands whose incoming **edge is executable**. A branch on a constant marks **only one** successor edge executable; on ⊥, both.
- **Init:** all values ⊤; only the entry edge executable.
- **Cost:** roughly O(SSA edges + CFG edges); each value lowers at most twice.
- **Why it wins:** finds constants that need dead branches removed first (and vice versa), which separate passes can't.

## 13. Faint (strongly live) variables
A stronger liveness for more aggressive DCE: `x` is live only if it's used by something that is itself live (or has a side effect). Dead loops like `i = i + 1` with no other use of `i` get removed.
- **Direction:** backward, may, meet ∪; **non-separable**.
- **Transfer per statement `x = e`:** IN = (OUT − {x}) ∪ (vars(e) if x ∈ OUT else ∅)
- **Side-effecting statements** (store, call, return, branch condition): IN = OUT ∪ vars used.
- **Boundary/init:** IN[exit] = ∅; ∅.

## 14. Interval (range) analysis
**Question:** what range of values can v hold here?
- **Direction:** forward. **Lattice:** intervals [lo, hi] ordered by containment; ⊥ = empty.
- **Meet (join):** hull: [a, b] ⊔ [c, d] = [min(a, c), max(b, d)].
- **Transfer:** interval arithmetic: `x = y + z` → [y.lo + z.lo, y.hi + z.hi]; `x = c` → [c, c]. Branches **refine**: on the true edge of `if (x < 10)`, x := x ⊓ [−∞, 9].
- **Infinite height!** A loop counter would climb [0,0], [0,1], [0,2], … forever. **Widening** (∇) jumps an unstable bound to ±∞ to force termination; **narrowing** afterwards recovers some precision.
- **Uses:** bounds-check elimination, overflow checks, choosing narrower integer types, vectorization trip counts.

## 15. Points-to analysis (flow-sensitive)
**Question:** which memory locations may pointer p point to here?
- **Direction:** forward, may, meet ∪ (per pointer).
- **Transfer per statement:**
  - `p = &x` → pt(p) := {x}
  - `p = q` → pt(p) := pt(q)
  - `p = *q` → pt(p) := ∪ pt(r) for r ∈ pt(q)
  - `*p = q` → if pt(p) = {r} (one concrete location): **strong update** pt(r) := pt(q); otherwise **weak update** pt(r) ∪= pt(q) for each r ∈ pt(p)
- **Flow-insensitive variants** (one solution for the whole function): Andersen (inclusion constraints, ~O(n³)) and Steensgaard (unification with union-find, almost linear, less precise).
- **Uses:** alias analysis for CSE, LICM, store forwarding, vectorization.

## 16. Nullness
- **Direction:** forward. **Lattice per variable:** {null, nonnull} below ⊤ = maybe-null (or the reverse order, by convention).
- **Transfer:** `p = new` → nonnull; `p = null` → null; `p = q` → copy q's state; dereferencing `*p` → afterwards nonnull (it would have trapped otherwise).
- **Edge-specific transfer:** on the true edge of `if (p != null)`, p := nonnull; on the false edge, p := null.
- **Uses:** null-check elimination, warnings.

## 17. Taint analysis
- **Direction:** forward, may, meet ∪.
- **Transfer:** sources (user input, network) taint their results; `x = f(y, z)` taints x if y or z is tainted (unless f is a sanitizer); sinks (SQL, `exec`) report if a tainted value reaches them.
- **Uses:** security analysis. Same machinery as reaching definitions with a different gen.

## 18–21. Lazy code motion (partial redundancy elimination)
Knoop, Rüthing & Steffen; Dragon book §9.5. Moves each expression to the **latest** point where it's still computed early enough to remove redundancy, minimizing register pressure. Assumes critical edges are split. All four are must/may bit-vector problems over expressions:

| Pass | Direction | Meet | Transfer | Boundary |
| --- | --- | --- | --- | --- |
| 18. **Anticipated** | Backward | ∩ | IN[B] = e_use[B] ∪ (OUT[B] − e_kill[B]) | IN[exit] = ∅ |
| 19. **Available** (will be) | Forward | ∩ | OUT[B] = (anticipated.IN[B] ∪ IN[B]) − e_kill[B] | OUT[entry] = ∅ |
| 20. **Postponable** | Forward | ∩ | OUT[B] = (earliest[B] ∪ IN[B]) − e_use[B] | OUT[entry] = ∅ |
| 21. **Used** | Backward | ∪ | IN[B] = (e_use[B] ∪ OUT[B]) − latest[B] | IN[exit] = ∅ |

Derived sets between passes:
- earliest[B] = anticipated.IN[B] − available.IN[B]
- latest[B] = (earliest[B] ∪ postponable.IN[B]) ∩ (e_use[B] ∪ ¬ ∩_{S ∈ succ(B)} (earliest[S] ∪ postponable.IN[S]))

Rewrite: insert `t = a op b` at the start of B for expressions in latest[B] ∩ used.OUT[B]; replace original computations in B (e_use[B]) with t, except where latest[B] ∩ ¬used.OUT[B] (computed and used only there).

---

## ML graph analogs
- **Shape / dtype propagation** (fake tensors, Toy shape inference): forward, one pass in topological order on a DAG, no fixed point needed.
- **Tensor liveness → memory planning:** backward, last use of each tensor, one pass.
- **Constant folding of frozen weights:** forward constant propagation where parameters are constants.
- **Symbolic shape ranges** (`Dim(min, max)`, `s0 ∈ [2, 16]`): interval analysis on symbolic dims.
- **Device/placement or layout propagation:** forward lattice analyses with meet at multi-input ops.
