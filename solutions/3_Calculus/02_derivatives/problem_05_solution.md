# Problem 5. The Chain Rule as Working Through Layers

## Question

For

```math
f(x)=(3x^2-2x+1)^5,
```

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule.

Explain the origin of the additional factor.

## Solution

### 1. Identifying the layers

The inner function is

```math
g(x)=3x^2-2x+1.
```

The outer function raises its input to the fifth power:

```math
h(u)=u^5.
```

Therefore,

```math
f(x)=h(g(x)).
```

### 2. Differentiating each layer

The derivative of the inner function is

```math
g'(x)=6x-2.
```

The derivative of the outer function with respect to its input u is

```math
h'(u)=5u^4.
```

Evaluating this at u=g(x) gives

```math
h'(g(x))=5(3x^2-2x+1)^4.
```

### 3. Applying the chain rule

The chain rule states that

```math
f'(x)=h'(g(x))g'(x).
```

Therefore,

```math
\boxed{f'(x)=5(3x^2-2x+1)^4(6x-2)}.
```

Equivalently,

```math
\boxed{f'(x)=10(3x-1)(3x^2-2x+1)^4}.
```

### 4. Explaining the additional factor

The factor 5(3x²−2x+1)^4 measures how the outer function changes with its input.

That input is itself a function of x, changing at the rate 6x−2. Therefore, we must multiply by this inner derivative.

In derivative notation,

```math
\frac{df}{dx}=\frac{dh}{du}\frac{du}{dx},
\qquad u=g(x).
```

Omitting 6x−2 would account only for the outer layer and would not give the rate of change with respect to x.
