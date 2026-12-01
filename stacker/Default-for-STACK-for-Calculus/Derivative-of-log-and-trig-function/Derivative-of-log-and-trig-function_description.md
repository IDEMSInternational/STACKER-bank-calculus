GOAL: The student differentiates a sum of a cosine and a sine with linear arguments, and the natural log of a quadratic in y.
DESCRIPTION: Two parts: (1) f(x) = p cos(a x) + q sin(b x), type f'(x); (2) g(y) = ln(u(y)) with u a polynomial in y of degree at most 2, type g'(y). Each answer goes into an algebraic box.
STRUCTURE: Two independent parts shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: `coef_cos` is 2 or 3, `coef_sin` 2 to 5, `a` 1 to 5 and `b` 1 to 5 but not `a`. In `u_y` the y^2 coefficient is 0, 1 or 2, and the y coefficient and constant are each -5 to 5, zero allowed.
ANSWER TESTS: Part 1: -p a sin(a x) + q b cos(b x), any equivalent form. Part 2: u'(y)/u(y), any equivalent form. Decimals are refused.
FEEDBACK: Part 1: an antiderivative of f (no constant) scores 0 with a message saying the student integrated; the right derivative written in y instead of x scores 0.5. Part 2 has the same two checks, but the antiderivative is taken with respect to x and the variable swap is applied to an answer already in y. The worked solution differentiates each trig term with the chain rule and uses ln(u)' = u'/u.
KEYWORDS: derivatives of sine and cosine, chain rule, derivative of ln, quotient form u'/u, polynomials, derivative, sine, cosine, natural logarithm, ln, chain rule, trigonometric, logarithmic differentiation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
