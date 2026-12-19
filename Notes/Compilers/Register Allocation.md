## Example
- K = 2 ; so something has to spill

| Index | Instruction | Live After | Pressure |
| ----- | ----------- | ---------- | -------- |
| 1     | a = load p  | a          | 1        |
| 2     | b = load q  | a, b       | 2        |
| 3     | c = a + b   | a, b, c    | 3        |
| 4     | d = a \* c  | b, c, d    | 3        |
| 5     | e = c + d   | b, e       | 2        |
| 6     | f = b + e   | f          | 1        |
| 7     | return f    | --         | 0        |
- As intervals:
	- `a[1, 4], b[2, 6], c[3, 5], d[4, 5], e[5, 6], f[6, 7]`

## Chaitin Briggs
### Build
![[Chaiten-Briggs]]
### Simplify

| Node | Neighbors  | Degree | Degree (after removing degree < K) |
| ---- | ---------- | ------ | ---------------------------------- |
| A    | B, C       | 2      | 2                                  |
| B    | A, C, D, E | 4      | 3                                  |
| C    | A, B, D    | 3      | 3                                  |
| D    | B, C       | 2      | 2                                  |
| E    | B          | 1      | --                                 |
| F    | --         | 0      | --                                 |
- Remove node with degree < K
	- Remove F & E to the stack
	- Reduce degree to reflect node removal
- Every node has degree >= K -> Stuck
### Spill
- Cost = # defs + # uses

| Node | Degree | Cost | Cost/degree |
| ---- | ------ | ---- | ----------- |
| A    | 2      | 3    | 3/2 = 1.5   |
| B    | 4      | 3    | 3/4 = 0.75  |
| C    | 3      | 3    | 3/3 = 1.0   |
| D    | 2      | 2    | 2/2 = 1.0   |
| E    | 1      | 2    | 2/1 = 2.0   |
| F    | 0      | 1    | 1/0         |
- B has the lowest cost/degree. Spill candidate
	- Cheap values that interfere with many nodes are the best to spill
- Degree after removing B
	- A = 1; C = 2; D = 1
- Push A & D to the stack
	- C degree drops, so push it to the stack
- Simplify has finished
	- Stack: C, D, A, B*, E, F
### Select
- pop each node and give it a color

| Node | Colored Neighbors      | Register         |
| ---- | ---------------------- | ---------------- |
| C    | none                   | r1               |
| D    | C (r1)                 | r2               |
| A    | C (r1)                 | r2               |
| B*   | A (r2), C (r1), D (r2) | no color - spill |
| E    | none colored yet       | r1               |
| F    | --                     | r1               |
### Rewrite and repeat
- Spill Everywhere

| Index | Instruction        | Live After | Pressure | Instructions       |
| ----- | ------------------ | ---------- | -------- | ------------------ |
| 1     | a = load p         | a          | 1        | r2 = load p        |
| 2     | b0 = load q        | a, b0      | 2        | r1 = load q        |
| 2S    | store b0 -> [slot] | a          | 1        | store r1 -> [slot] |
| 3L    | b1 = load [slot]   | a, b1      | 2        | r1 = load [slot]   |
| 3     | c = a + b1         | a, c       | 2        | r1 = r2 + r1       |
| 4     | d = a \* c         | c, d       | 2        | r2 = r2 \* r1      |
| 5     | e = c + d          | e          | 1        | r1 = r1 + r2       |
| 6L    | b2 = load [slot]   | b2, e      | 2        | r2 =  load [slot]  |
| 6     | f = b2 + e         | f          | 1        | r1 = r2 + r1       |
| 7     | return f           | --         | 0        | return r1          |
## Linear Scan
- sort intervals by start
- walk them once
- at each interval
	- expire: remove active intervals that ended
	- if a register is free assign it
	- spill the interval that ends furthest away

| Interval | Expire | Active Before | Action                            |
| -------- | ------ | ------------- | --------------------------------- |
| a[1,4]   | --     | --            | a -> r1                           |
| b[2,6]   | --     | a             | b -> r2                           |
| c[3,5]   | --     | a(4), b(6)    | Spill b (ends farther (6)); c->r2 |
| d[4,5]   | a      | c             | d -> r1                           |
| e[5,6]   | c,d    | --            | e -> r2                           |
| f[6,7]   | e      | --            | f -> r1                           |
## LLVM greedy
- PQ of live intervals
- __and__ a matrix recording of physical register `LiveRegMatrix`
- intervals are precise - they have holes
- Stages in `RegAllocGreedy`:
	- `RS_Assign
	- `RS_Split`
	- `RS_Spill`
	- `RS_Done`
- Spill weight
	- sum of uses & defs
	- weighted by block frequency
	- divided by interval size

| Interval | Weight (def + use) | Spill Weight |
| -------- | ------------------ | ------------ |
| a[1,4]   | 3                  | 3/2 = 1.5    |
| b[2,6]   | 3                  | 3/4 = 0.75   |
| c[3,5]   | 3                  | 3/3 = 1.0    |
| d[4,5]   | 2                  | 2/2 = 1.0    |
| e[5,6]   | 2                  | 2/1 = 2.0    |
| f[6,7]   | 1                  | 1/0          |
max heap PQ by interval size
1. Assign
	1. b -> r1
	2. a -> r2
2. Evict
	1. c overlaps b & a, no free register
	2. evict an interval with lower spill weight, b < c, evict b
	3. b is back in PQ, c -> r1
3. Split
	1. b can't evict a or c (lower spill weight)
	2. Split considerations in order:
		1. region split around blocks or loops with high register pressure
		2. local split in 1 block
		3. per-instruction split around uses
	3. b is split into:
		1. b1[2,3] : def + 1st use; stops where c starts
		2. b2[5.5,6] : a reload before its 2nd use b2 -> r2 (a & d are dead)

| Interval  | Degree | Weight (def + use) | Spill Weight |
| --------- | ------ | ------------------ | ------------ |
| b1[2,3]   | 1 (a)  | 2                  | 2/1 = 2      |
| b2[5.5,6] | 1 (e)  | 2                  | 2/1 = 2      |
4. Spill
	1. whatever can't fit goes to `InlineSpiller` : store after def, reload before use
5. Rematerialize
	1. Recreate the definition, avoid a store
		1. global vars

| Index    | Instruction        | Live After | Pressure | Instructions       |
| -------- | ------------------ | ---------- | -------- | ------------------ |
| 1        | a = load p         | a          | 1        | r2 = load p        |
| 2        | b1 = load q        | a, b1      | 2        | r1 = load q        |
| 2S       | store b1 -> [slot] | a, b1      | 2        | store r1 -> [slot] |
| 3        | c = a + b1         | a, c       | 2        | r1 = r2 + r1       |
| 4        | d = a \* c         | c, d       | 2        | r2 = r2 \* r1      |
| 5        | e = c + d          | e          | 1        | r1 = r1 + r2       |
| 6L (5.5) | b2 = load [slot]   | b2, e      | 2        | r2 =  load [slot]  |
| 6        | f = b2 + e         | f          | 1        | r1 = r2 + r1       |
| 7        | return f           | --         | 0        | return r1          |
