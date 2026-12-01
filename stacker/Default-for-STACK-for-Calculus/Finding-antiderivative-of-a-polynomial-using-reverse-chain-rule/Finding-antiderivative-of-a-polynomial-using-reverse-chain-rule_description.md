GOAL: The student integrates a power of a linear expression by the reverse chain rule, dividing by the new power and by the coefficient of x.
DESCRIPTION: The student is asked for the antiderivative of (bx + a)^n, for example (5x + 3)^4. They enter one algebraic expression with a constant of integration.
STRUCTURE: One part, one box, one tree (`prt1`) with five nodes.
RANDOMIZATION: `coeff_x` is an integer from 2 to 10, `coeff_constant` from 1 to 9, and `power` from 2 to 6.
ANSWER TESTS: The answer is (bx + a)^(n+1)/(b(n+1)) + c. The Int test with respect to x accepts any antiderivative with an arbitrary constant.
FEEDBACK: A right answer without the constant gets 0.5 and a reminder about the constant. These mistakes get 0, each with a note: not dividing by b, multiplying by n+1 instead of dividing, and differentiating instead of integrating. The worked solution states the rule for (bx + a)^n, applies it, and notes that the method works for any linear inner function.
KEYWORDS: indefinite integrals; power rule for integration; reverse chain rule for a linear inner function; constant of integration, antiderivative, reverse chain rule, substitution, linear inner function, power rule, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
