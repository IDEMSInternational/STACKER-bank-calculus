GOAL: The student finds the antiderivative of ln(ax)/x by substitution.
DESCRIPTION: Evaluate ∫ ln(a·x)/x dx. There is one algebraic box for the antiderivative, for example ½(ln(ax))² + c.
STRUCTURE: One part.
RANDOMIZATION: `aa` is an integer from 3 to 8.
ANSWER TESTS: Int test against `ta` with respect to x. Any antiderivative counts, for example ½ln²x + ln a·ln x, but a constant is required.
FEEDBACK: No mistakes are recognised beyond the Int test's own messages. Penalty 0.1. The worked solution substitutes u = ax and then A = ln u, reaching ½A² + c.
KEYWORDS: u-substitution; derivative of ln; indefinite integrals; constant of integration, indefinite integral, natural logarithm, ln x over x, substitution, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
