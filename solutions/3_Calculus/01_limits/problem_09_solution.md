# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

```math
f(x)=\frac1{x-2}
```

as x approaches 2.

Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### 1. Left-hand limit

When x approaches 2 from the left, x-2 is negative and approaches zero.

Its reciprocal is therefore negative and grows without bound in magnitude:

```math
\boxed{\lim_{x\to2^-}\frac1{x-2}=-\infty}.
```

For example:

| x | f(x) |
|---|---|
| 1.9 | -10 |
| 1.99 | -100 |
| 1.999 | -1000 |

These values illustrate the behavior. The conclusion follows from taking the reciprocal of an arbitrarily small negative denominator.

### 2. Right-hand limit

When x approaches 2 from the right, x-2 is positive and approaches zero.

Its reciprocal grows without bound:

```math
\boxed{\lim_{x\to2^+}\frac1{x-2}=+\infty}.
```

For example:

| x | f(x) |
|---|---|
| 2.1 | 10 |
| 2.01 | 100 |
| 2.001 | 1000 |

### 3. Two-sided limit

The one-sided limits have opposite signs and do not agree. Therefore,

```math
\boxed{\lim_{x\to2}\frac1{x-2}\text{ does not exist}}.
```

In particular, there is neither a finite two-sided limit nor a common infinite limit.

### 4. Vertical asymptote and graph behavior

Since the function is unbounded as x approaches 2 from either side, its vertical asymptote is

```math
\boxed{x=2}.
```

The graph is the graph of y=1/x shifted two units to the right.

For a sketch:

- Draw the vertical asymptote x=2 as a dashed line.
- For x<2, draw the branch below the x-axis, falling toward negative infinity as x approaches 2.
- For x>2, draw the branch above the x-axis, rising toward positive infinity as x approaches 2.
- Mark points such as (1,-1) and (3,1) to position the branches.

Far from x=2, both branches approach the horizontal asymptote y=0. The function is undefined at x=2.
