# Reaching Definitions Practice

A worked practice problem: gen/kill, the iteration to a fixed point, use-def chains, and how the result connects to SSA φ placement.

Related: [[Dataflow Analyses]], [[Liveness Analysis Practice]], [[Dominance Trees and Frontiers]], [[Compiler & Graph Fundamentals]]

---

## Problem

```
          ┌──────────────┐
          │ B1           │
          │ d1: a = 0    │
          │ d2: b = 1    │
          └──────┬───────┘
                 ▼
          ┌──────────────┐◄─────────────┐
          │ B2           │              │
          │ d3: c = a + b│              │
          └──┬────────┬──┘              │
             ▼        ▼                 │
   ┌────────────┐  ┌────────────┐       │
   │ B3         │  │ B4         │       │
   │ d4: a = c  │  │ d6: c = 5  │       │
   │ d5: b = 2  │  │            │       │
   └─────┬──────┘  └─────┬──────┘       │
         └───────┬───────┘              │
                 ▼                      │
          ┌──────────────┐              │
          │ B5           │──────────────┘  (back edge)
          │ d7: a = a + 1│
          └──────┬───────┘
                 ▼
          ┌──────────────┐
          │ B6  use a,b,c│
          └──────────────┘
```

Edges: B1→B2, B2→B3, B2→B4, B3→B5, B4→B5, B5→B2, B5→B6.

### Tasks
1. **gen and kill.** Write `gen(B)` and `kill(B)` for B1 through B6.
2. **Equations.** Write the transfer function and the meet operator. Is this a forward or a backward analysis, and what's the starting value for `OUT`?
3. **Iterate.** Visit the blocks in reverse postorder (B1, B2, B3, B4, B5, B6) and fill in `IN` and `OUT` for each pass until nothing changes. How many passes does it take, counting the final pass that confirms nothing changed?
4. **Use-def chains.** Which definitions reach:
   - (a) the use of `a` in d3,
   - (b) the use of `b` in d3,
   - (c) the use of `c` in d4,
   - (d) the use of `a` in d7,
   - (e) `a`, `b` and `c` at the entry to B6?
5. **Apply it.**
   - Can constant propagation replace `b` in d3 with a constant? Why or why not?
   - Is `c` a constant at B6?
6. **Bonus (SSA).** If you converted this to SSA, which blocks would need φs, and for which variables? Relate your answer to the dominance frontier.

Hint for task 3: the back edge B5→B2 is the reason a single pass isn't enough. Watch what new information reaches B2 from B5 on the second pass, and which block that changes downstream.

---

## Solution

### 1. gen and kill

First list every definition of each variable, because kill sets come from these lists:

| Variable | Definitions |
|---|---|
| a | d1, d4, d7 |
| b | d2, d5 |
| c | d3, d6 |

For each block:
- **gen(B)** = the definitions in B that are still the last definition of their variable when B ends. A later definition of the same variable inside B would replace an earlier one; that doesn't happen in this example.
- **kill(B)** = every *other* definition of a variable that B defines.

| Block | Defines | gen | kill |
|---|---|---|---|
| B1 | a, b | {d1, d2} | {d4, d7, d5} |
| B2 | c | {d3} | {d6} |
| B3 | a, b | {d4, d5} | {d1, d7, d2} |
| B4 | c | {d6} | {d3} |
| B5 | a | {d7} | {d1, d4} |
| B6 | nothing | ∅ | ∅ |

Common mistakes:
- Kill sets hold definition **labels**, not variable names. "B3 kills a" is wrong; "B3 kills d1 and d7" is right. This is why `def(B)`, a set of variables, can't be used as a kill set.
- You can leave a block's own definitions out of its kill set. They'd be added back by gen anyway, so the result is the same.

### 2. Equations

```
OUT(B) = gen(B) ∪ (IN(B) − kill(B))      transfer function
IN(B)  = ∪ OUT(P) over predecessors P   meet operator = union
```
- **Forward** analysis: facts flow from definitions down to uses.
- **May** analysis: a definition reaches if it reaches along *some* path, so the meet is **union**.
- Start every `OUT` at **∅**, and `IN(B1)` = ∅ because nothing is defined before entry.

Predecessors: B2 ← {B1, B5}, B3 ← {B2}, B4 ← {B2}, B5 ← {B3, B4}, B6 ← {B5}.

### 3. Iteration in reverse postorder

#### Pass 1
| Block | IN | − kill | ∪ gen = OUT |
|---|---|---|---|
| B1 | ∅ | ∅ | **{d1,d2}** |
| B2 | OUT1 ∪ OUT5 = {d1,d2} ∪ ∅ = {d1,d2} | {d1,d2} | **{d1,d2,d3}** |
| B3 | {d1,d2,d3} | {d3} | **{d3,d4,d5}** |
| B4 | {d1,d2,d3} | {d1,d2} | **{d1,d2,d6}** |
| B5 | {d3,d4,d5} ∪ {d1,d2,d6} = {d1,d2,d3,d4,d5,d6} | {d2,d3,d5,d6} | **{d2,d3,d5,d6,d7}** |
| B6 | {d2,d3,d5,d6,d7} | same | **{d2,d3,d5,d6,d7}** |

When B2 was evaluated in pass 1, `OUT(B5)` was still ∅. The back edge hasn't contributed anything yet.

#### Pass 2: information arrives over the back edge
| Block | IN | OUT | Changed? |
|---|---|---|---|
| B1 | ∅ | {d1,d2} | no |
| B2 | {d1,d2} ∪ **{d2,d3,d5,d6,d7}** = {d1,d2,d3,d5,d6,d7} | − {d6} ∪ {d3} = **{d1,d2,d3,d5,d7}** | **yes**: gained d5 and d7 |
| B3 | {d1,d2,d3,d5,d7} | − {d1,d2,d7} ∪ {d4,d5} = {d3,d4,d5} | no (B3 kills or regenerates everything new) |
| B4 | {d1,d2,d3,d5,d7} | − {d3} ∪ {d6} = **{d1,d2,d5,d6,d7}** | **yes**: gained d5 and d7 |
| B5 | {d3,d4,d5} ∪ {d1,d2,d5,d6,d7} = {d1,…,d7} | − {d1,d4} ∪ {d7} = {d2,d3,d5,d6,d7} | no |
| B6 | {d2,d3,d5,d6,d7} | same | no |

#### Pass 3
Since `OUT(B5)` didn't change, `IN(B2)` is the same as in pass 2, so nothing downstream changes either. **Fixed point reached.**

**Answer: 3 passes** (two that change something, one that confirms). This matches the Kam–Ullman bound for RPO: (loop-connectedness d = 1 back edge on any path) + 2 = 3.

#### Final solution
| Block | IN | OUT |
|---|---|---|
| B1 | ∅ | {d1, d2} |
| B2 | {d1, d2, d3, d5, d6, d7} | {d1, d2, d3, d5, d7} |
| B3 | {d1, d2, d3, d5, d7} | {d3, d4, d5} |
| B4 | {d1, d2, d3, d5, d7} | {d1, d2, d5, d6, d7} |
| B5 | {d1, d2, d3, d4, d5, d6, d7} | {d2, d3, d5, d6, d7} |
| B6 | {d2, d3, d5, d6, d7} | {d2, d3, d5, d6, d7} |

### 4. Use-def chains

The rule: for a use of v at the start of block B, take the definitions of v in `IN(B)`. If v is defined earlier in the same block, only that local definition reaches.

| Use | Reaching definitions | Why |
|---|---|---|
| (a) `a` in d3 | **d1, d7** | IN(B2) contains a's definitions d1 (first iteration) and d7 (around the back edge). d4 is killed by d7 in B5 before it can reach B2. |
| (b) `b` in d3 | **d2, d5** | d2 on the first iteration; d5 from the B3 path on later iterations. |
| (c) `c` in d4 | **d3** only | IN(B3) has only d3 for c (d6 is killed when d3 runs in B2). It's also local logic: B2 always runs just before B3. |
| (d) `a` in d7 | **d1, d4, d7** | d4 via B3; through B4: d1 on the first iteration, d7 on later ones. |
| (e) at B6 | a: **d7**; b: **d2, d5**; c: **d3, d6** | B5 always redefines a, so only d7 reaches. b and c depend on which side of the branch was taken. |

### 5. Applying it

- **Is `b` in d3 a constant? No.** Two definitions reach it, d2 (`b = 1`) and d5 (`b = 2`), with different values. Constant propagation would need every reaching definition to give the same constant. If d5 were `b = 1`, the answer would be yes, which is exactly what SCCP's meet over φ operands computes.
- **Is `c` a constant at B6? No.** d3 (`c = a + b`, not constant) and d6 (`c = 5`) both reach.
- The same information also supports:
  - **DCE:** a definition that reaches no use is dead. Every definition here reaches some use, so nothing is dead.
  - **Loop-invariant code motion:** d6 `c = 5` is invariant, but it doesn't dominate the loop exit, so you can't hoist it into the preheader unconditionally.

### 6. Bonus: SSA φ placement

**Dominators:** B1 dominates everything. B2 dominates B3, B4, B5 and B6. B5 dominates B6. B3 and B4 each dominate only themselves.

**Dominance frontiers:** DF(X) = blocks where X's dominance stops: X dominates a predecessor but doesn't strictly dominate the block.

| X | DF(X) | Why |
|---|---|---|
| B1 | ∅ | dominates everything |
| B2 | {B2} | B2 dominates B5, B5→B2, and B2 doesn't *strictly* dominate itself. Loop headers are in their own frontier. |
| B3 | {B5} | B5's other predecessor is B4 |
| B4 | {B5} | same, for B3 |
| B5 | {B2} | back edge |
| B6 | ∅ | |

**Iterated dominance frontier per variable.** Start from the blocks that define the variable. Each φ is itself a new definition, so keep adding frontiers until nothing changes.

| Variable | Defining blocks | DF⁺ | φs at |
|---|---|---|---|
| a | B1, B3, B5 | DF(B3)=B5, DF(B5)=B2, DF(B2)=B2 | **B2, B5** |
| b | B1, B3 | DF(B3)=B5 → B5 now defines b → DF(B5)=B2 | **B2, B5** |
| c | B2, B4 | DF(B2)=B2, DF(B4)=B5, DF(B5)=B2 | **B2, B5** |

Pruned SSA drops one of these: at the entry to B2, `c` isn't live, because d3 redefines it before any use. So **pruned SSA removes the φ for c at B2**; minimal SSA keeps it.

The φs carry the same information as reaching definitions:

```
B2:  a2 = φ(a1 [B1], a5 [B5])     ← d1, d7    matches 4(a)
     b2 = φ(b1 [B1], b4 [B5])     ← d2, d5    matches 4(b)
B5:  a4 = φ(a3 [B3], a2 [B4])     ← d4, and d1/d7 through B4   matches 4(d)
     b4 = φ(b3 [B3], b2 [B4])
     c4 = φ(c2 [B3], c3 [B4])     ← d3, d6   matches 4(e)
```

Each φ operand corresponds to a set of reaching definitions. In SSA every use has exactly one reaching definition, so you don't need to run the reaching-definitions dataflow analysis at all.

---

## What to take away

1. **Kill sets list definition labels,** which is why `def(B)` doesn't work as a kill set.
2. **The back edge is why one pass isn't enough.** Pass 1 sees nothing from B5. Pass 2 brings d5 and d7 into B2, which changes B4. Pass 3 confirms. RPO keeps the number of passes to roughly the loop depth + 2.
3. **Union as the meet means "may reach".** One definition on some path is enough. Liveness uses union too, but runs backward. Available expressions uses intersection ("must").
4. **SSA φs encode reaching definitions directly,** which is why compilers convert to SSA instead of repeatedly running this analysis.
