# Problem 9. An Oblique Asymptote

## Question

Analyze the asymptotes of

```math
f(x)=\frac{x^2+1}{x-1}.
```

Perform polynomial division and explain why the remainder term vanishes for large |x|.

## Solution

### 1. Domain and polynomial division

The domain excludes x=1.

Polynomial division gives

```math
x^2+1=(x-1)(x+1)+2.
```

Therefore,

```math
f(x)=x+1+\frac2{x-1}.
```

### 2. Oblique asymptote

Subtract the candidate line:

```math
f(x)-(x+1)=\frac2{x-1}.
```

As x tends to either positive or negative infinity, |x−1| tends to infinity. Hence,

```math
\lim_{x\to\pm\infty}\frac2{x-1}=0.
```

Therefore,

```math
\boxed{y=x+1\text{ is the oblique asymptote}}.
```

The numerator of the remainder term is fixed while its denominator grows without bound, so the vertical difference between the graph and the line tends to zero.

For x>1 the graph lies above the asymptote; for x<1 it lies below it.

### 3. Vertical asymptote

At x=1, the numerator equals 2 and does not vanish. Using the decomposition,

```math
\lim_{x\to1^-}f(x)=-\infty,
\qquad
\lim_{x\to1^+}f(x)=+\infty.
```

Thus,

```math
\boxed{x=1\text{ is a vertical asymptote}}.
```

There are no other vertical asymptotes because the denominator has no other zeros. There is no horizontal asymptote because f(x) grows like x+1.
