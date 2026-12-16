# Exercise 4. Powers and Oscillation

## Question

Analyze the sequences

```math
\left(\frac23\right)^n,
\qquad
\left(\frac32\right)^n,
\qquad
(-1)^n,
\qquad
\frac{(-1)^n}{n}.
```

For each sequence, describe the type of behavior and justify your answer.

## Solution

### 1. The sequence (2/3)^n

The base satisfies

```math
0<\frac23<1.
```

Each term is obtained by multiplying the previous term by 2/3. Therefore, the terms are positive and strictly decreasing.

A geometric sequence with a base between zero and one converges to zero:

```math
\boxed{\lim_{n\to\infty}\left(\frac23\right)^n=0}.
```

### 2. The sequence (3/2)^n

The base is greater than one, so the positive terms increase.

To verify that they grow without bound, Bernoulli's inequality gives

```math
\left(\frac32\right)^n
=\left(1+\frac12\right)^n
\geq1+\frac n2.
```

Since the right-hand side tends to positive infinity,

```math
\boxed{\left(\frac32\right)^n\to+\infty}.
```

Thus, the sequence is unbounded and has no finite limit.

### 3. The sequence (-1)^n

The terms alternate between -1 and 1.

The even-indexed subsequence satisfies

```math
(-1)^{2k}=1,
```

while the odd-indexed subsequence satisfies

```math
(-1)^{2k+1}=-1.
```

These subsequences have different limits. Since every subsequence of a convergent sequence must have the same limit, the original sequence does not converge.

It is bounded but oscillates without approaching one value.

### 4. The sequence (-1)^n/n

The signs alternate, but the absolute values decrease to zero:

```math
\left|\frac{(-1)^n}{n}\right|=\frac1n\to0.
```

Equivalently,

```math
-\frac1n\leq\frac{(-1)^n}{n}\leq\frac1n.
```

Both bounds tend to zero, so the squeeze theorem gives

```math
\boxed{\lim_{n\to\infty}\frac{(-1)^n}{n}=0}.
```

This sequence oscillates, but its oscillation amplitude tends to zero. Therefore, oscillation does not necessarily prevent convergence.

### 5. Comparison

| Sequence | Behavior | Limit |
|---|---|---|
| (2/3)^n | Positive and decreasing | 0 |
| (3/2)^n | Increasing without bound | +∞ |
| (-1)^n | Bounded oscillation of constant amplitude | Does not exist |
| (-1)^n/n | Alternating signs with amplitude tending to zero | 0 |
