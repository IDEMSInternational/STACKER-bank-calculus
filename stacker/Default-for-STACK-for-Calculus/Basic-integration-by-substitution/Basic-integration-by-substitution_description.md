GOAL: The student integrates x^(n−1)·(a x^n + b)^m by substitution.
DESCRIPTION: The student is asked to find ∫ f(x) dx for f(x) = x^(n−1)(a x^n + b)^m, for example x^3(−2x^4 + 5)^7, by substitution. There is one algebraic box, and floats are forbidden.
STRUCTURE: One part, one box, one single-node tree.
RANDOMIZATION: `n` is 3 to 6, `m` is 5 to 9, and `a` and `b` are whole numbers from −5 to 5, excluding 0.
ANSWER TESTS: The Int test with respect to x, against the antiderivative plus c. Any correct antiderivative is accepted, with any constant of integration (the Int test's standard behaviour), and the expanded form counts too.
FEEDBACK: 1 or 0, with no messages. The worked solution sets u = a x^n + b, finds du, and integrates (1/(na))·u^m to get (a x^n + b)^(m+1)/(na(m+1)) + c.
KEYWORDS: integration by substitution; reverse chain rule; power rule for integration; constant of integration, substitution, u-substitution, indefinite integral, antiderivative, power of a polynomial

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
