# Problem 3. The Product Rule — Why Is It Needed?

## Question

For

```math
f(x)=(x^2+1)e^x,
```

compute the derivative.

Then compare the correct result with the incorrect idea

```math
f'(x)=(2x)e^x
```

and explain which term is missing.

## Solution

### 1. Identifying the factors

The function is a product of

```math
u(x)=x^2+1,
\qquad
v(x)=e^x.
```

Their derivatives are

```math
u'(x)=2x,
\qquad
v'(x)=e^x.
```

### 2. Applying the product rule

The product rule states that

```math
(uv)'=u'v+uv'.
```

Therefore,

```math
f'(x)=2xe^x+(x^2+1)e^x.
```

Factoring out e^x gives

```math
\boxed{f'(x)=e^x(x^2+2x+1)=e^x(x+1)^2}.
```

### 3. Explaining the missing term

The proposed expression 2xe^x contains only u'v. It differentiates the first factor while leaving the second unchanged.

However, e^x also changes with x. Its contribution is

```math
uv'=(x^2+1)e^x.
```

This is the missing term.

The product rule accounts for the variation of both factors. Treating e^x as a constant would omit part of the rate of change.

### 4. Comparing at a simple point

At x=0, the correct derivative gives

```math
f'(0)=e^0(0+1)^2=1.
```

The incorrect expression gives

```math
2(0)e^0=0.
```

The different values show that the missing term affects the result.
