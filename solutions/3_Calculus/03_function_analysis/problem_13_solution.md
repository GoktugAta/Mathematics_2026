# Problem 13. A Logarithm and an Asymptote

## Question

Perform a complete analysis of

```math
f(x)=\frac{\ln x}{x},
\qquad x>0.
```

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

### 1. Domain, zero, and sign

The domain is

```math
D_f=(0,\infty).
```

Since x is positive, the function has the sign of ln x:

- Negative on (0,1).
- Zero at x=1.
- Positive on (1,∞).

There is no y-intercept.

### 2. Limits and asymptotes

As x tends to zero from the right, ln x tends to negative infinity and 1/x grows positively. Hence,

```math
\boxed{\lim_{x\to0^+}\frac{\ln x}{x}=-\infty}.
```

Thus, x=0 is a vertical asymptote.

As x tends to positive infinity, ln x grows more slowly than x:

```math
\boxed{\lim_{x\to\infty}\frac{\ln x}{x}=0}.
```

For example, writing t=ln x gives ln x/x=t/e^t, which tends to zero.

Therefore, y=0 is a horizontal asymptote, approached from above.

### 3. Monotonicity and maximum

The derivative is

```math
f'(x)=\frac{1-\ln x}{x^2}.
```

The denominator is positive. Therefore, f'(x)>0 for x<e and f'(x)<0 for x>e.

The function increases on (0,e) and decreases on (e,∞), giving the unique global maximum

```math
\boxed{f(e)=\frac1e,\qquad \text{maximum at }\left(e,\frac1e\right)}.
```

There is no minimum, since the function is unbounded below near zero.

### 4. Curvature and inflection point

Differentiating again:

```math
f''(x)=\frac{2\ln x-3}{x^3}.
```

Thus, the graph is concave down on (0,e^(3/2)) and convex, or concave up, on (e^(3/2),∞).

The inflection point is

```math
\boxed{\left(e^{3/2},\frac{3}{2e^{3/2}}\right)}.
```

### 5. Sketch information

Begin near the vertical asymptote x=0 with the graph tending to negative infinity. Draw it increasing through (1,0) to the maximum (e,1/e).

After the maximum, the graph decreases while remaining positive, changes curvature at the inflection point, and approaches y=0 from above.

The domain, intercept, asymptotes, derivative signs, maximum, and curvature are needed to place the branches and turning behavior correctly.
