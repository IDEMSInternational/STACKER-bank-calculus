GOAL: The student finds the antiderivative of a polynomial times e^(−kx) by repeated integration by parts.
DESCRIPTION: Evaluate ∫ (polynomial)·e^(−bx) dx. There is one algebraic box for the antiderivative.
STRUCTURE: One part.
RANDOMIZATION: `aa` is an integer from 0 to 2 and `bb` = `aa` + 1. The polynomial is the expansion of (x^bb − aa)(x + bb), so it is quadratic, cubic or quartic, and the exponential is e^(−bb·x).
ANSWER TESTS: Int test against `ta` with respect to x, its automatic messages hidden. Any antiderivative with a constant counts.
FEEDBACK: The right antiderivative without a constant gets 0.5 and a reminder about the constant. Differentiating the product instead of integrating gets 0, with no message. Penalty 0.1. The worked solution names u and dv, finds du and v, writes the first application of the formula, sets up a second one, and then states the answer.
KEYWORDS: integration by parts; repeated integration by parts; integrals of exponentials; constant of integration, integration by parts, indefinite integral, polynomial times exponential, e^(-kx), repeated parts

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
