GOAL: The student differentiates a linear polynomial times e raised to a polynomial, using the product and chain rules.
DESCRIPTION: The student finds f'(x) for f(x) = v(x) e^(u(x)), with v linear and u of degree at most 2, and types it into one algebraic box.
STRUCTURE: A single part marked by `prt1`.
RANDOMIZATION: In `v_x` the x coefficient is a nonzero integer -5 to 5 and the constant -5 to 5. In `u_x` the x^2 coefficient is 0, 1 or 2, the x coefficient a nonzero integer -5 to 5 and the constant -5 to 5.
ANSWER TESTS: The right answer is v' e^u + v u' e^u, stored factored; any equivalent form counts (AlgEquiv); decimals are refused.
FEEDBACK: An answer equal to Maxima's antiderivative of f (no constant) scores 0.5 with a message that the student integrated instead of differentiating. Any other wrong answer scores 0. The worked solution names v and u, finds v' and u', and applies (v e^u)' = v' e^u + v u' e^u.
KEYWORDS: product rule, chain rule, derivative of the exponential function, polynomials, derivative, exponential, product rule, chain rule, e^x, differentiate

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
