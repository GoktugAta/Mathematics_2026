# Problem 4. A Quotient and Domain Control

## Question

For

```math
f(x)=\frac{x^2+1}{x-1},
```

determine the domain, compute the derivative, simplify the result, and explain why the restriction x≠1 remains important.

## Solution

### 1. Determining the domain

The denominator must be nonzero:

```math
x-1\neq0.
```

Therefore,

```math
\boxed{D_f=\mathbb{R}\setminus\{1\}}.
```

### 2. Applying the quotient rule

Let

```math
u(x)=x^2+1,
\qquad
v(x)=x-1.
```

Then

```math
u'(x)=2x,
\qquad
v'(x)=1.
```

The quotient rule gives

```math
f'(x)=\frac{u'v-uv'}{v^2}.
```

Thus,

```math
f'(x)
=\frac{2x(x-1)-(x^2+1)}{(x-1)^2}.
```

### 3. Simplifying the derivative

Expand the numerator:

```math
2x(x-1)-(x^2+1)
=2x^2-2x-x^2-1
=x^2-2x-1.
```

Therefore,

```math
\boxed{f'(x)=\frac{x^2-2x-1}{(x-1)^2},\qquad x\neq1}.
```

Since

```math
x^2-2x-1=(x-1)^2-2,
```

an equivalent form is

```math
\boxed{f'(x)=1-\frac2{(x-1)^2},\qquad x\neq1}.
```

### 4. Why the restriction remains important

The original function is undefined at x=1, so it cannot have a derivative there.

The derivative formula also has a zero denominator at x=1. Its numerator equals -2 at that point, so there is no common factor that could remove the denominator.

Hence,

```math
\boxed{D_{f'}=\mathbb{R}\setminus\{1\}}.
```

Algebraic simplification does not make the original function or its derivative defined at an excluded point.
