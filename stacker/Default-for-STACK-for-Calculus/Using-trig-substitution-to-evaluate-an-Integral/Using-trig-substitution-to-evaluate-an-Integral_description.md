GOAL: Evaluate the integral of t^3 (k t^2 - a^2)^(n/2) with a secant substitution, then u = tan theta, and return to t.
DESCRIPTION: The student evaluates the indefinite integral of m t^3 (k t^2 - a^2)^(3/2) or ^(5/2) dt by trig substitution and types the antiderivative, with a constant, in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `coeff_tcubed` (m) is 1 to 3; `coeff_tsquared` (k) is 3 to 9; `aa` (a) is 2 to 4; `num` (n) is 3 or 5.
ANSWER TESTS: The key `ta` (`expr13`) is built by following the substitution in Maxima and includes `+c`. It is compared with AlgEquiv, so equivalent forms count but the constant must be named `c`.
FEEDBACK: The antiderivative without a constant (`mistake_1`) gets 0.5. Differentiating instead (`mistake_2`) gets 0. An answer left in u (`mistake_3`) gets 0.5. Each has a comment. The worked solution sets t = (a/sqrt(k)) sec theta, removes the root, rewrites sec^2 as tan^2 + 1, substitutes u = tan theta and returns to t.
KEYWORDS: trigonometric substitution, Pythagorean identities, u-substitution, integrating polynomials, substituting back, constant of integration, trig substitution, secant substitution, indefinite integral, Pythagorean identity, back substitution, integration techniques

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
