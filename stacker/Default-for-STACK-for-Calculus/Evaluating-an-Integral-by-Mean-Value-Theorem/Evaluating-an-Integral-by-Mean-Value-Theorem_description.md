GOAL: The student finds the point c where a decreasing linear function equals its average value over [0,4].
DESCRIPTION: Given f(x) = constant - coeff_2*x on [0,4], the text asks for the average value and for c with f(c) equal to it, but there is only one algebraic box, for c.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `constant` is drawn from 5 to 9 and `coeff_2` from 2 to 5. The answer does not depend on them: for any linear function on [0,4], c is the midpoint, 2.
ANSWER TESTS: The answer is `ta`, which evaluates to 2 (`(sol4,2)` returns its last element). AlgEquiv, so any equivalent form counts.
FEEDBACK: Right or wrong only, no specific feedback. The worked solution states the formula f(c) = 1/(b-a) times the integral, integrates, and solves for c.
KEYWORDS: average value of a function; mean value theorem for integrals; definite integral of a linear function; solving a linear equation, mean value theorem for integrals, average value, linear function, definite integral, value of c

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
