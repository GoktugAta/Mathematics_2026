# Exercise 8. A Square Root in a Function Limit

## Question

Compute

```math
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
```

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

### 1. Identifying the indeterminate form

Direct substitution gives

```math
\frac{\sqrt4-2}{4-4}=\frac00.
```

This does not determine the limit, so we first simplify the expression.

### 2. Rationalizing the numerator

Multiply the numerator and denominator by the conjugate √x+2:

```math
\frac{\sqrt{x}-2}{x-4}
=
\frac{(\sqrt{x}-2)(\sqrt{x}+2)}
{(x-4)(\sqrt{x}+2)}.
```

Using the difference-of-squares identity gives

```math
(\sqrt{x}-2)(\sqrt{x}+2)=x-4.
```

Therefore, for x≥0 and x≠4,

```math
\frac{\sqrt{x}-2}{x-4}
=
\frac{x-4}{(x-4)(\sqrt{x}+2)}
=
\frac1{\sqrt{x}+2}.
```

### 3. Taking the limit

The simplified denominator tends to 4, which is nonzero. Thus,

```math
\boxed{
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
=
\frac1{\sqrt4+2}
=
\frac14
}.
```

### 4. Comparing with Exercise 3

In Exercise 3, the expression was

```math
\sqrt{n^2+5n}-n.
```

Multiplication by its conjugate converted the numerator into a difference of squares and canceled the n² terms.

Here, the same identity produces the factor x-4, which cancels with the denominator for x≠4.

The sequence problem involved n tending to infinity and the form ∞−∞. This problem involves a real variable approaching 4 and the form 0/0. In both cases, conjugation preserves the expression on its relevant domain and reveals a form whose limit can be evaluated.
