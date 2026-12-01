GOAL: The student integrates a constant over the n-th root of a linear expression in t by substituting u for that expression.
DESCRIPTION: The student finds ∫ k/(a − b·t)^(1/n) dt by substitution, for example ∫ 6/(5 − 2t)^(1/3) dt, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with four nodes in a chain.
RANDOMIZATION: `numerator` is an integer from 2 to 10, `constant_denom_1` from 1 to 7, `coeff_denom_2` from 1 to 5, and the root index `power` from 2 to 10.
ANSWER TESTS: The right answer is Maxima's antiderivative plus c, equivalent to −k·n/(b(n−1))·(a − bt)^((n−1)/n) + c. Node 0 uses the Int test in t, quiet, which accepts any antiderivative with a constant of integration.
FEEDBACK: A missing constant (`mistake_2`) gets 0.5 with a reminder. An answer left in u (`mistake_3`) is meant to get 0.5. A derivative gets 0 with a message. A worked solution substitutes u = a − bt, integrates in u and substitutes back.
KEYWORDS: integration by substitution; negative fractional powers; power rule; constant of integration, substitution, n-th root, fractional power, linear denominator, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
