GOAL: The student integrates a constant over a quadratic by completing the square and using the arctangent standard integral.
DESCRIPTION: The student evaluates the integral of constant/(x^2 + 2*aa*x + aa^2 + bb^2), given expanded, and types the antiderivative into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `constant` is drawn from 3 to 8, `aa` from -5 to 5 (0 possible), and `bb` from 1 to 6.
ANSWER TESTS: The key `ta` is 1/b*atan((x+aa)/bb)+c, and the Int test is taken with respect to x. The correct antiderivative is (constant/bb)*atan((x+aa)/bb)+c.
FEEDBACK: Right or wrong only. The worked solution completes the square and applies the standard integral, ending with the correct (constant/a)*atan(u/a)+c.
KEYWORDS: completing the square; standard integral of 1/(a^2+u^2); inverse tangent; substitution; constant of integration, integral, arctangent, inverse tan, completing the square, quadratic denominator, substitution, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
