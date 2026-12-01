GOAL: The student integrates x^(a−1) times the n-th root of (C − x^a) using u-substitution.
DESCRIPTION: The student finds ∫ x^(a−1)(C − x^a)^(1/n) dx by substitution, in one algebraic box, with decimals refused.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `constant` (C) is drawn from 50..149, `power` (n) from 2..9 and `aa` (a) from 2..6.
ANSWER TESTS: The key is −(1/a)·(n/(n+1))(C − x^a)^((n+1)/n) + c, accepted up to an added constant (Int test).
FEEDBACK: Giving the derivative of the integrand instead of an antiderivative gets 0 with a message. Giving the right antiderivative without the constant gets 0.5 and a reminder about the constant. The worked solution sets u = C − x^a, rewrites dx, integrates u^(1/n) with the power rule and substitutes back. The penalty is 0.1 per extra try.
KEYWORDS: indefinite integrals, u-substitution, chain rule in reverse, power rule for integration, constant of integration, integral, antiderivative, substitution, u-substitution, root, power rule, indefinite integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
