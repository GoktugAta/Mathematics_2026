# Problem 14. Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at x=0 of

```math
f(x)=
\begin{cases}
x^2, & x\geq0,\\
ax, & x<0.
\end{cases}
```

For which values of a is the function continuous?

For which values do the one-sided derivatives exist and agree?

For which value of a is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

### 1. Checking continuity

The function value at zero is

```math
f(0)=0^2=0.
```

The right-hand limit is

```math
\lim_{x\to0^+}f(x)=\lim_{x\to0^+}x^2=0.
```

For every real a, the left-hand limit is

```math
\lim_{x\to0^-}f(x)=\lim_{x\to0^-}ax=0.
```

Both one-sided limits equal f(0). Therefore,

```math
\boxed{f\text{ is continuous at }0\text{ for every }a\in\mathbb{R}}.
```

### 2. Computing the right-hand derivative

Use the difference quotient at zero:

```math
f'_+(0)=\lim_{h\to0^+}\frac{f(h)-f(0)}h.
```

For h>0, f(h)=h². Hence,

```math
f'_+(0)=\lim_{h\to0^+}\frac{h^2}{h}
=\lim_{h\to0^+}h
=0.
```

### 3. Computing the left-hand derivative

For h<0, f(h)=ah. Therefore,

```math
f'_-(0)=\lim_{h\to0^-}\frac{ah-0}{h}
=\lim_{h\to0^-}a
=a.
```

Thus, both one-sided derivatives exist for every real a:

```math
\boxed{f'_-(0)=a,\qquad f'_+(0)=0}.
```

### 4. Determining differentiability

The derivative at zero exists precisely when the two one-sided derivatives agree:

```math
a=0.
```

Therefore,

```math
\boxed{f\text{ is differentiable at }0\text{ if and only if }a=0}.
```

For this value,

```math
\boxed{f'(0)=0}.
```

### 5. Why continuity is not enough

Continuity requires the function values to approach f(0). Differentiability additionally requires the difference quotients from both sides to approach the same finite slope.

For example, when a=1, both branches meet at (0,0), so the function is continuous. However, the left-hand slope is 1 and the right-hand slope is 0. The graph has a corner, and the derivative does not exist.

Thus, continuity alone does not guarantee differentiability.
