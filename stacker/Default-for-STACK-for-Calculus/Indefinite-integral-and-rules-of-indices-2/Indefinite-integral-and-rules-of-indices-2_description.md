GOAL: Rewrite a constant over x^n·√x as a single negative fractional power and integrate it with the power rule.
DESCRIPTION: The student finds the antiderivative of k/(x^n √x) and types it in one algebraic box.
STRUCTURE: One part.
RANDOMIZATION: `numerator` is an integer from 2 to 10 and `power_x` an integer from 1 to 5.
ANSWER TESTS: The Int test in x against the antiderivative + c: any antiderivative with a constant of integration is accepted, whatever the constant is called.
FEEDBACK: A missing constant gets 0.5. Minus the integrand gets 0, with a message about not dividing by n+1. The right answer with the opposite sign (sign lost when dividing by a negative exponent) gets 0.25. The derivative of the integrand gets 0. Each comes with a reminder of the power rule. The worked solution rewrites the integrand as one power of x and applies the rule.
KEYWORDS: laws of indices; negative and fractional exponents; power rule for integration; constant of integration, antiderivative, power rule, indices, fractional power, square root, negative exponent

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
