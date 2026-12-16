# Problem 12. Several Rules at Once

## Question

For

```math
f(x)=(x^2+1)^3e^x,
```

compute the derivative.

Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors.

Finally, organize the result by factoring out common factors.

## Solution

### 1. Planning the differentiation

The whole expression is a product of (x²+1)³ and e^x, so we apply the product rule.

The first factor is a composition: the inner function is x²+1 and the outer function cubes its input. Therefore, its derivative requires the chain rule.

### 2. Differentiating the factors

Let

```math
u(x)=(x^2+1)^3,
\qquad
v(x)=e^x.
```

By the chain rule,

```math
u'(x)=3(x^2+1)^2(2x)=6x(x^2+1)^2.
```

The second factor has derivative

```math
v'(x)=e^x.
```

### 3. Applying the product rule

Using (uv)'=u'v+uv' gives

```math
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x.
```

### 4. Factoring common factors

Both terms contain e^x(x²+1)². Factoring it out gives

```math
f'(x)=e^x(x^2+1)^2\left(6x+x^2+1\right).
```

Therefore,

```math
\boxed{f'(x)=e^x(x^2+1)^2(x^2+6x+1)}.
```

The product rule accounts for the variation of both factors, while the chain rule supplies the additional factor 2x when differentiating the first factor.
