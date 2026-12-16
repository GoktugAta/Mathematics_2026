# Problem 13. A Multi-Layer Composition

## Question

For

```math
f(x)=e^{\sin(x^2)},
```

compute the derivative.

First write the layers

```math
x\longmapsto x^2
\longmapsto\sin(x^2)
\longmapsto e^{\sin(x^2)},
```

and explain why differentiation moves through them in the reverse order.

## Solution

Angles are measured in radians.

### 1. Identifying the layers

Write the composition using intermediate variables:

```math
u=x^2,
\qquad
v=\sin u,
\qquad
f=e^v.
```

The function is evaluated by first squaring x, then taking the sine, and finally applying the exponential function.

### 2. Differentiating from the outer layer inward

The derivatives of the individual layers are

```math
\frac{df}{dv}=e^v,
\qquad
\frac{dv}{du}=\cos u,
\qquad
\frac{du}{dx}=2x.
```

The chain rule combines them:

```math
\frac{df}{dx}
=\frac{df}{dv}\frac{dv}{du}\frac{du}{dx}.
```

Substituting the original expressions gives

```math
f'(x)=e^{\sin(x^2)}\cos(x^2)(2x).
```

Therefore,

```math
\boxed{f'(x)=2x\cos(x^2)e^{\sin(x^2)}}.
```

### 3. Why we work in reverse order

The outermost operation is the exponential, so we first differentiate it with respect to its input, leaving that input unchanged.

We then multiply by the derivative of its input, sin(x²). This requires another chain-rule step, producing cos(x²) and then the factor 2x.

Thus, working from the outside inward ensures that the rate of change of every layer is included. Omitting either cos(x²) or 2x would miss part of the composition.
