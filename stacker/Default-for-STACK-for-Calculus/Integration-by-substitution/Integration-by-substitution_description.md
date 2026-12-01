GOAL: The student integrates a high power of a linear expression by substituting u for that expression.
DESCRIPTION: The student finds ∫ (a + b·t)^n dt, for example ∫ (3 − 5x)^12 dx, and types the antiderivative in one algebraic box. The text says "Find the antiderivatives or evaluate the definite integral", but the integral is always indefinite.
STRUCTURE: One part, one box, marked by `prt1` with three nodes in a chain.
RANDOMIZATION: `aa` is an integer from 1 to 5, `bb` an integer from −8 to 8 other than 0 and 1, the variable `tt` one of t, x, z, and the power from 9 to 16.
ANSWER TESTS: The right answer is (a + bt)^(n+1)/(b(n+1)) + c. Node 0 uses AlgEquiv against that expression including c, so only an equivalent form with exactly the constant c is accepted.
FEEDBACK: The derivative gets 0 with a message, and an answer in u (`mistake_2`) gets 0 with a hint. No partial credit. A worked solution substitutes u = a + bt, integrates (1/b)u^n and substitutes back.
KEYWORDS: substitution with a linear inner function; power rule; constant of integration, substitution, linear function, high power, indefinite integral, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
