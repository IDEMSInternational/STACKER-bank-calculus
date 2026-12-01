GOAL: The student finds the derivative of c x^n by evaluating the limit of its difference quotient as h tends to 0.
DESCRIPTION: The student is shown f'(x) = lim as h tends to 0 of (c(x+h)^n - c x^n)/h, and enters f'(x) in one algebraic box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `coef` (c) is an integer from 1 to 100 and `power` (n) is an integer from 2 to 6.
ANSWER TESTS: n c x^(n-1), checked with the Diff answer test in x, so any equivalent form is accepted.
FEEDBACK: No mistakes are recognised: 1 mark or 0. The worked solution expands the numerator, factors out h, cancels it, and lets h tend to 0.
KEYWORDS: derivative from first principles; difference quotient; binomial expansion; factoring out h; limits as h tends to 0, first principles, difference quotient, limit definition of derivative, monomial, power rule, h to 0

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
