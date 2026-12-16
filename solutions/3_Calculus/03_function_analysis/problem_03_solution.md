# Problem 3. A Rational Function

## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

```math
f(x)=\frac{x+1}{x-2}.
```

Finally, sketch a graph consistent with all the information obtained.

## Solution

### 1. Domain and intercepts

The denominator must be nonzero:

```math
\boxed{D_f=\mathbb{R}\setminus\{2\}}.
```

A zero occurs when the numerator is zero and the denominator is nonzero:

```math
x+1=0,
\qquad x=-1.
```

Thus, the x-intercept is (-1,0).

The y-intercept is

```math
f(0)=-\frac12,
```

so it is (0,-1/2).

### 2. Finding the asymptotes

Rewrite the function:

```math
f(x)=1+\frac3{x-2}.
```

As x approaches 2,

```math
\lim_{x\to2^-}f(x)=-\infty,
\qquad
\lim_{x\to2^+}f(x)=+\infty.
```

Therefore, the vertical asymptote is

```math
\boxed{x=2}.
```

As x tends to either positive or negative infinity, 3/(x-2) tends to zero. Hence,

```math
\lim_{x\to\pm\infty}f(x)=1,
```

so the horizontal asymptote is

```math
\boxed{y=1}.
```

The graph never crosses y=1 because 3/(x-2) is never zero.

### 3. Analyzing monotonicity

Using the quotient rule:

```math
f'(x)
=\frac{(x-2)-(x+1)}{(x-2)^2}
=-\frac3{(x-2)^2}.
```

The denominator is positive throughout the domain. Therefore,

```math
f'(x)<0\qquad\text{for every }x\neq2.
```

Thus, f is strictly decreasing on each interval

```math
\boxed{(-\infty,2)\qquad\text{and}\qquad(2,\infty)}.
```

There are no local extrema.

The intervals must be treated separately because the function is undefined at x=2.

### 4. Sketch description

Draw the dashed asymptotes x=2 and y=1.

For x<2, the graph lies below y=1. It approaches y=1 from below as x tends to negative infinity, passes through (-1,0) and (0,-1/2), and falls to negative infinity as x approaches 2 from the left.

For x>2, the graph lies above y=1. It falls from positive infinity near x=2 and approaches y=1 from above as x tends to positive infinity.
