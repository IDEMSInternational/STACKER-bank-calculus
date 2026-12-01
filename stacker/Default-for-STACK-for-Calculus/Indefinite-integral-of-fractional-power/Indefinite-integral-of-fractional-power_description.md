GOAL: Integrate x raised to a positive non-integer rational power with the power rule.
DESCRIPTION: The student finds the antiderivative of x^(p/q) and types it in one algebraic box.
STRUCTURE: One part.
RANDOMIZATION: `denom` is an integer from 2 to 8; `numerator` is from 1 to 8, excluding multiples of `denom` so that the power is never a whole number. The fraction may reduce (2/4 is shown as 1/2).
ANSWER TESTS: AlgEquiv against x^(r+1)/(r+1) + c, so the constant must be called c.
FEEDBACK: A missing constant gets 0.5. x^(r+1)+c without the division gets 0. The constant times the power raised (multiplying by r+1 instead of dividing) gets 0. A node for differentiating instead is meant to give 0. Each message reminds of the power rule. The worked solution states the rule and the result.
KEYWORDS: power rule for integration with rational exponents; constant of integration, antiderivative, power rule, rational exponent, fractional power, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
