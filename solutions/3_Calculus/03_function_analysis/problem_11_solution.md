# Problem 11. A Parameter and the Number of Extrema

## Question

For

```math
f_a(x)=x^3-3ax,
```

depending on a, determine the number of critical points and their character.

Separate the parameter cases and justify why the structure of the graph changes.

## Solution

### 1. Critical-point equation

For every real a, the domain is all real numbers and

```math
f_a'(x)=3x^2-3a=3(x^2-a).
```

The derivative exists everywhere, so the critical numbers satisfy x²=a.

### 2. Case a>0

There are two critical numbers:

```math
x=-\sqrt a,\qquad x=\sqrt a.
```

The derivative is positive outside these numbers and negative between them.

Therefore, the function increases, then decreases, then increases. It has a local maximum at

```math
\boxed{\left(-\sqrt a,2a^{3/2}\right)}
```

and a local minimum at

```math
\boxed{\left(\sqrt a,-2a^{3/2}\right)}.
```

Neither is global because the cubic is unbounded above and below.

### 3. Case a=0

The function becomes f_0(x)=x³, with

```math
f_0'(x)=3x^2.
```

There is one critical number, x=0. The derivative is positive on both sides, so there is no extremum.

Since f_0''(x)=6x changes sign at zero, (0,0) is a stationary inflection point. The function is strictly increasing on ℝ.

### 4. Case a<0

Since x²−a=x²+|a|>0,

```math
f_a'(x)>0
```

for every real x.

Thus, the function is strictly increasing, has no critical points, and has no extrema.

### 5. Comparison

| Parameter | Critical points | Character |
|---|---|---|
| a>0 | Two | One local maximum and one local minimum |
| a=0 | One | Stationary inflection point |
| a<0 | None | Strictly increasing everywhere |

As a decreases to zero from above, the two critical points merge at the origin. For negative a, the derivative has no zeros, so the turning points disappear.
