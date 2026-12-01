GOAL: The student integrates (a + bx + cx^3)/x by splitting it into simple terms, one of which gives a logarithm.
DESCRIPTION: The student is asked for the indefinite integral of (a + b x + c x^3)/x dx, typed in one algebraic box with a constant of integration.
STRUCTURE: One box, one tree (`prt1`).
RANDOMIZATION: `aa` is 2 or 3, `bb` from 3 to 7, `cc` from 3 to 5.
ANSWER TESTS: a·ln x + b x + c x^3/3 + c, checked with the integration test in x, which accepts any antiderivative up to a constant (and normally expects the constant to be written).
FEEDBACK: The integration test's own messages (for example a missing constant). The worked solution divides through, applies linearity and integrates each term.
KEYWORDS: indefinite integrals, linearity, power rule for integration, integral of 1/x, constant of integration, indefinite integral, antiderivative, integral of 1/x, natural log, power rule, linearity

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
