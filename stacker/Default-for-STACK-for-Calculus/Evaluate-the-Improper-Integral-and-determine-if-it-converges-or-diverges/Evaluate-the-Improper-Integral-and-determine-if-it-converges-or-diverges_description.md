GOAL: The student evaluates an improper integral whose integrand is unbounded at the upper limit, using a limit and a u-substitution, and decides whether it converges.
DESCRIPTION: Evaluate ∫ w/∛(w² − c) dw from `lower_limit` (0 or 1) to √c, in one algebraic box. Then say whether the integral is convergent, divergent, or "convergent and divergent" in a dropdown. The integrand is unbounded at w = √c but integrable, so the expected choice is always "convergent".
STRUCTURE: Two parts shown together: the value (`prt1`) and the verdict (`prt2`), marked separately.
RANDOMIZATION: `const1` is one of the squares 4, 9, 16, 25, 36, 49, 64, 81, 100. `lower_limit` is 0 or 1. The order of the three dropdown options is shuffled.
ANSWER TESTS: Value: AlgEquiv against `ta_2`, a limit worked out by Maxima. Verdict: AlgEquiv against "convergent".
FEEDBACK: Two mistake nodes, both for 0 marks: "integrated without the limits" and "interchanged the limits". Both use the same value, the antiderivative `int(func,w)`. Penalty 0.1. The worked solution replaces the endpoint by t → √c⁻, substitutes u = w² − c, changes the limits, integrates and takes the limit, then states the rule for convergence.
KEYWORDS: improper integrals; one-sided limits; u-substitution; fractional powers; convergence and divergence, improper integral, convergence, divergence, discontinuous integrand, u-substitution, cube root, limit

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
