GOAL: The student integrates constant/(a^2+x^2) to an inverse tangent.
DESCRIPTION: The student evaluates the integral of constant/(aa+x^2), where aa is a perfect square, and types the antiderivative into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `constant` is drawn from 3 to 8. `aa` is k^2, with k drawn from 3 to 9.
ANSWER TESTS: The key `ta` is atan(x/a_value)+c, and the Int test is taken with respect to x. The correct antiderivative is (constant/a_value)*atan(x/a_value)+c, which is computed as `ta1` but never used.
FEEDBACK: Right or wrong only. The worked solution states the standard integral, identifies u and a, and gives (constant/a)*atan(x/a)+c.
KEYWORDS: standard integral of 1/(a^2+u^2); inverse tangent; pulling out a constant factor; constant of integration, inverse tangent, arctan, atan, standard integral, a^2+x^2, inverse trigonometric, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
