# Problem 2. Powers, Roots, and the Domain

## Question

For

```math
f(x)=2\sqrt{x}-\frac3{x^2}+x^{3/2},
```

1. Rewrite the function using powers.
2. Determine the domain.
3. Compute the derivative.
4. Compare the domain of the function with the domain of its derivative.

## Solution

### 1. Rewriting using powers

Use

```math
\sqrt{x}=x^{1/2},
\qquad
\frac1{x^2}=x^{-2}.
```

Therefore,

```math
\boxed{f(x)=2x^{1/2}-3x^{-2}+x^{3/2}}.
```

### 2. Determining the domain

For the real square root and the power x^(3/2), we require x≥0.

The denominator x² must be nonzero, so x≠0.

Combining these conditions gives

```math
\boxed{D_f=(0,\infty)}.
```

### 3. Computing the derivative

Apply the power rule term by term:

```math
f'(x)
=2\left(\frac12\right)x^{-1/2}
-3(-2)x^{-3}
+\frac32x^{1/2}.
```

Simplifying gives

```math
\boxed{f'(x)=x^{-1/2}+6x^{-3}+\frac32x^{1/2}}.
```

Equivalently,

```math
\boxed{f'(x)=\frac1{\sqrt{x}}+\frac6{x^3}+\frac32\sqrt{x}},
\qquad x>0.
```

### 4. Comparing the domains

The derivative exists for every x>0. Its formula contains 1/√x and 1/x³, so zero is excluded, and negative x-values are not allowed in the real square root.

Thus,

```math
\boxed{D_{f'}=(0,\infty)=D_f}.
```

Although differentiating a square-root term introduces a denominator, the original function already excluded x=0 because of -3/x². Therefore, differentiation causes no further reduction of the domain in this example.
