# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set.

For the sequence, compute several values for increasingly large n. For the function, prepare a table of values with arguments approaching the limit point from the left and right.

Sketch the behavior of both objects. Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

### 1. Choosing a sequence

Choose the sequence from Exercise 1:

```math
a_n=\frac{4n^2-3n+1}{2n^2+5n-7}.
```

We use n≥2 because the denominator is zero at n=1. Omitting an initial index does not affect the limit.

The following values are rounded to six decimal places:

| n | a_n |
|---|---|
| 2 | 1.000000 |
| 5 | 1.264706 |
| 10 | 1.526749 |
| 100 | 1.936624 |
| 1000 | 1.993517 |

The values suggest that the sequence approaches 2 from below.

### 2. Analytical result for the sequence

Dividing by n² gives

```math
a_n=
\frac{4-\frac3n+\frac1{n^2}}
{2+\frac5n-\frac7{n^2}}.
```

Since the terms involving 1/n and 1/n² tend to zero,

```math
\boxed{\lim_{n\to\infty}a_n=2}.
```

We can also check which side of 2 contains the terms:

```math
a_n-2
=
\frac{-13n+15}{2n^2+5n-7}.
```

For n≥2, the numerator is negative and the denominator is positive. Thus, a_n<2, consistent with the table.

### 3. Sketching the sequence

Place n on the horizontal axis and a_n on the vertical axis. Plot the table entries as isolated points and draw the horizontal reference line y=2.

The points lie below y=2 and approach it as n increases. Since this is a sequence, only integer indices are plotted.

### 4. Choosing a function

Choose the function from Exercise 7:

```math
f(x)=\frac{x^2-4x+3}{x-3},
\qquad x\neq3.
```

We investigate its behavior as x approaches 3.

### 5. Values approaching from both sides

| x approaching from the left | f(x) | x approaching from the right | f(x) |
|---|---|---|---|
| 2.9 | 1.9 | 3.1 | 2.1 |
| 2.99 | 1.99 | 3.01 | 2.01 |
| 2.999 | 1.999 | 3.001 | 2.001 |

From the left, the values approach 2 from below. From the right, they approach 2 from above.

Both sides suggest the same limit.

### 6. Analytical result for the function

Factor the numerator:

```math
x^2-4x+3=(x-1)(x-3).
```

For x≠3,

```math
f(x)=\frac{(x-1)(x-3)}{x-3}=x-1.
```

Therefore,

```math
\boxed{\lim_{x\to3}f(x)=2}.
```

More explicitly,

```math
|f(x)-2|=|x-3|.
```

For any ε>0, choosing δ=ε ensures that

```math
0<|x-3|<\delta
\quad\Longrightarrow\quad
|f(x)-2|<\varepsilon.
```

This directly verifies the definition of the limit.

### 7. Sketching the function

Draw the straight line y=x-1 with an open circle at (3,2).

The open circle shows that f(3) is undefined. The line approaches height 2 from both sides of x=3, so the missing function value does not prevent the limit from existing.

### 8. Observation versus proof

The numerical tables agree with the analytical results, but they examine only finitely many inputs. They cannot rule out different behavior at untested inputs.

Similarly, a sketch has limited resolution and may hide oscillations or other behavior.

A proof must establish that all sufficiently late sequence terms, or all sufficiently close function arguments, satisfy the required closeness to the proposed limit.

Here, division by n² proves the sequence limit, while factorization and the epsilon-delta argument prove the function limit. The tables and sketches illustrate these conclusions.
