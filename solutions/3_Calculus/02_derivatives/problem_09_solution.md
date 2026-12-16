# Problem 9. A Logarithm and the Chain Rule

## Question

For

```math
f(x)=\ln(x^2+1),
```

compute the derivative.

Then determine the sign of f'(x) for x<0, x=0, and x>0, and describe qualitatively how the function behaves around zero.

## Solution

### 1. Checking the domain

Since

```math
x^2+1>0
```

for every real x, the logarithm is defined on all of ℝ.

### 2. Applying the chain rule

The inner function and its derivative are

```math
g(x)=x^2+1,
\qquad
g'(x)=2x.
```

Using the derivative of the natural logarithm gives

```math
f'(x)=\frac{g'(x)}{g(x)}.
```

Therefore,

```math
\boxed{f'(x)=\frac{2x}{x^2+1}}.
```

### 3. Determining the sign

The denominator x²+1 is always positive. Therefore, the sign of f'(x) is determined by the numerator 2x.

| Value of x | Sign of f'(x) | Behavior |
|---|---|---|
| x<0 | Negative | Strictly decreasing |
| x=0 | Zero | Horizontal tangent |
| x>0 | Positive | Strictly increasing |

### 4. Describing the behavior around zero

The function decreases toward x=0 and increases after x=0. Thus, it has a minimum at zero.

Its value there is

```math
f(0)=\ln1=0.
```

In fact, x²+1≥1 implies

```math
f(x)=\ln(x^2+1)\geq0,
```

with equality only at x=0. Therefore,

```math
\boxed{(0,0)\text{ is the unique global minimum}}.
```

The tangent line at this point is y=0.

Also,

```math
f(-x)=\ln((-x)^2+1)=f(x),
```

so the graph is symmetric about the y-axis.
