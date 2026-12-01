GOAL: Integrate x times the exponential of a linear function of x by parts.
DESCRIPTION: The student finds the indefinite integral of x e^(a x + b) dx and types it in one algebraic box.
STRUCTURE: One part, marked by the tree `Result`.
RANDOMIZATION: `rdm1` is an integer from 2 to 5 and `rdm2` from 1 to 7.
ANSWER TESTS: The Int test in x against `ta`: any antiderivative is accepted, but the constant of integration is required (a test case checks that an answer without one is marked wrong). The box also requires lowest terms and checks the answer type.
FEEDBACK: Right or wrong, with the Int test's own messages (for example a missing constant). The worked solution sets u = x, dv = e^(ax+b) dx and applies the formula.
KEYWORDS: integration by parts; integral of the exponential of a linear function; constant of integration, integration by parts, exponential, x times e, antiderivative, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
