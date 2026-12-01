GOAL: The student finds an indefinite integral of a multiple of x over a root of x^2 − k by substituting u = x^2 − k.
DESCRIPTION: The student finds ∫ a·x/(x^2 − k)^(1/n) dx by substitution, for example ∫ 4x/(x^2 − 3)^(1/5) dx, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1`. If node 0 fails, node 1 checks for a missing constant. Only if that is true does it go on to nodes 2 and 3; if false the marking ends.
RANDOMIZATION: `coeff_numerator` is an integer from 2 to 9, `constant_denom` from 1 to 7, and the root index `power` from 2 to 10.
ANSWER TESTS: The right answer is Maxima's antiderivative plus c, equivalent to a·n/(2(n−1))·(x^2 − k)^((n−1)/n) + c. Node 0 uses the Int test in x, quiet, which accepts any antiderivative with a constant of integration.
FEEDBACK: A missing constant gets 0.5 with a reminder. Nodes 2 (answer in u, +0.5) and 3 (derivative, 0) are only reached after node 1 is true, so they never apply to such answers. A worked solution substitutes u = x^2 − k, integrates in u and substitutes back.
KEYWORDS: substitution in integrals, power rule for integration, fractional exponents, constant of integration, indefinite integral, u-substitution, antiderivative, root, fractional power, constant of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
