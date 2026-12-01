GOAL: The student integrates a power of a linear expression by reversing the chain rule, including the constant of integration.
DESCRIPTION: The student finds the antiderivative of (`coeff_x`x + `coeff_constant`)^`power` and types it, with its constant, in one algebraic box.
STRUCTURE: A single part, `ans1`, marked by `prt1`.
RANDOMIZATION: `coeff_x` is an integer from 2 to 10, `coeff_constant` from 1 to 9 and `power` from 2 to 6.
ANSWER TESTS: (`coeff_x`x + `coeff_constant`)^(`power`+1)/(`coeff_x`(`power`+1)) + c, by algebraic equivalence. There is no antiderivative test, so the constant must be written c. An expanded antiderivative, which differs by a constant, is marked wrong.
FEEDBACK: The right antiderivative without + c gets 0.5, with a note about the constant of integration. Three more mistakes get 0 with a note, but only on paper: not dividing by the inner derivative, differentiating instead of integrating, and multiplying by n+1 instead of dividing. Penalty 0.1. The worked solution states the rule for the integral of (bx+a)^n and applies it.
KEYWORDS: indefinite integrals; reverse chain rule; power rule for integration; constant of integration, antiderivative, reverse chain rule, linear substitution, power rule, constant of integration, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
