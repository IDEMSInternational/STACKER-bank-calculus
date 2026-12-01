GOAL: The student integrates k·sin⁸(az)·cos⁵(az) by splitting off one cosine and substituting u = sin(az).
DESCRIPTION: Evaluate ∫ k·sin⁸(a·z)·cos⁵(a·z) dz, where the variable is a random letter. There is one algebraic box for the antiderivative.
STRUCTURE: One part.
RANDOMIZATION: The variable `zz` is one of x, y, z, p, q, r, s, t. `coef_z` is an integer from 1 to 5 and `coef_func` from 1 to 5.
ANSWER TESTS: Int test against `ta` with respect to `zz`. Any antiderivative counts, but a constant of integration is required.
FEEDBACK: The right antiderivative without a constant gets 0.5 with a message. Differentiating instead of integrating gets 0 with a message. Leaving the answer in u (k/a)(u⁹/9 − 2u¹¹/11 + u¹³/13) + c gets 0.5 with a message. Penalty 0.1. The worked solution rewrites cos⁴ as (1 − sin²)², substitutes u = sin(az), integrates the polynomial and substitutes back.
KEYWORDS: trigonometric integrals; Pythagorean identity; u-substitution; power rule, trigonometric integral, odd power of cosine, sine substitution, sin^8 cos^5, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
