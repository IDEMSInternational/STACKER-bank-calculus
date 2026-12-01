GOAL: The student computes the average value of a linear function on [0,b] and the point c where the function takes that value.
DESCRIPTION: Given f(x) = constant - coeff_2*x on [0, value_b], the student types the average value in one algebraic box and c in another.
STRUCTURE: Two parts shown together, each marked on its own: `prt1` for the average, `prt2` for c.
RANDOMIZATION: `constant` is drawn from 5 to 9, `coeff_2` from 2 to 5, and `value_b` from 1 to 5. `value_a` is fixed at 0.
ANSWER TESTS: Part 1's answer is `ta1`, which equals constant - coeff_2*value_b/2. Part 2's answer is `ta2`, which equals value_b/2. Both use AlgEquiv, and floats are forbidden, so a fraction must be typed exactly.
FEEDBACK: Right or wrong only on each part. The worked solution applies 1/(b-a) times the integral, evaluates the antiderivative at the bounds, and solves f(c) = average for c.
KEYWORDS: average value 1/(b-a) times the integral; mean value theorem for integrals; definite integral of a linear function; solving a linear equation, mean value theorem for integrals, average value, linear function, definite integral, value of c

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
