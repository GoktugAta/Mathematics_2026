# Problem 7. A Trigonometric Composition

## Question

For

```math
f(x)=\sin(x^2+1),
```

compute the derivative.

Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of f'(0).

## Solution

Angles are measured in radians.

### 1. Identifying the inner and outer functions

The inner function is

```math
g(x)=x^2+1.
```

The outer function is

```math
h(u)=\sin u.
```

Thus,

```math
f(x)=h(g(x)).
```

Their derivatives are

```math
g'(x)=2x,
\qquad
h'(u)=\cos u.
```

### 2. Applying the chain rule

The chain rule gives

```math
f'(x)=h'(g(x))g'(x).
```

Therefore,

```math
f'(x)=\cos(x^2+1)\cdot2x.
```

Hence,

```math
\boxed{f'(x)=2x\cos(x^2+1)}.
```

The factor 2x appears because the input of the sine function changes with x.

### 3. Determining the sign of f'(0)

Substitute x=0:

```math
f'(0)=2(0)\cos(0^2+1)=\boxed{0}.
```

Therefore, f'(0) is neither positive nor negative: it is zero.

The graph has a horizontal tangent at (0,sin 1).
