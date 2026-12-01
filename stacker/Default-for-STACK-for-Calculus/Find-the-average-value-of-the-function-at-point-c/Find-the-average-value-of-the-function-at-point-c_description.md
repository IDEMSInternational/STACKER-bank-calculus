GOAL: The student computes the average value of a linear function over an interval and the point c where the function takes that value.
DESCRIPTION: The student is given f(x) = x/k on [a, b]. One box asks for the average value f(c) (a numerical box) and another for the value of c given by the Mean Value Theorem (an algebraic box, decimals refused).
STRUCTURE: Two parts are shown together, with trees `prt1a` (average) and `prt1` (c). The value of c is marked against the true average, not the student's.
RANDOMIZATION: `constant_2` (k) is drawn from 2..4, `a` from 0..2 and `b2` is `a` plus 2..9.
ANSWER TESTS: Average: (a + b)/(2k), any equivalent form (AlgEquiv). c: (a + b)/2, any equivalent form.
FEEDBACK: No mistakes are recognised. The worked solution applies f(c) = (1/(b − a))∫ₐᵇ f(x) dx, integrates, and solves f(c) = average for c. The penalty is 0.1 per extra try.
KEYWORDS: definite integrals, average value of a function, mean value theorem for integrals, solving a linear equation, average value, mean value theorem, integral, definite integral, interval, linear function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
