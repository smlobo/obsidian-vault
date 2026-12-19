### Example
$$A=\begin{pmatrix}1&2\\3&4\end{pmatrix},\quad B=\begin{pmatrix}5&6\\7&8\end{pmatrix}$$
### Inner Product
Four dot products.
- $C_{11} = (1,2)\cdot(5,7) = 5+14 = 19$
- $C_{12} = (1,2)\cdot(6,8) = 6+16 = 22$
- $C_{21} = (3,4)\cdot(5,7) = 15+28 = 43$
- $C_{22} = (3,4)\cdot(6,8) = 18+32 = 50$
### Outer Product
Two rank-1 matrices, added together.
$$  
k=1:\ \begin{pmatrix}1\\3\end{pmatrix}\begin{pmatrix}5&6\end{pmatrix}=\begin{pmatrix}5&6\\15&18\end{pmatrix}  
\qquad  
k=2:\ \begin{pmatrix}2\\4\end{pmatrix}\begin{pmatrix}7&8\end{pmatrix}=\begin{pmatrix}14&16\\28&32\end{pmatrix}  
$$
$$C=\begin{pmatrix}19&22\\43&50\end{pmatrix}$$
#### Code
```python
inner (i, j, k):                 outer (k, i, j):
for i: for j:                    for k:
    for k:                           for i: for j:
        C[i][j] += A[i][k]*B[k][j]       C[i][j] += A[i][k]*B[k][j]
```

|                            | Inner product                                        | Outer product                                     |
| -------------------------- | ---------------------------------------------------- | ------------------------------------------------- |
| Unit of work               | 1 output, K multiply-adds                            | m×n outputs, one multiply-add each                |
| Reuse per loaded value     | each A and B element used once per dot product       | each $A_{ik}$ used n times, each $B_{kj}$ m times |
| Work per load (one k step) | 1 multiply-add per 2 loads                           | m·n multiply-adds per m + n loads                 |
| Dependences                | one serial chain of K additions into one accumulator | m·n independent accumulators                      |
