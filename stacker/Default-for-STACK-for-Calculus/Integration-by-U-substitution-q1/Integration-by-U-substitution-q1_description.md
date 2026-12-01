GOAL: Integrate x^(n-1)(x^n + k) by substituting u = x^n + k.
DESCRIPTION: The student evaluates the indefinite integral of x^(n-1)(x^n + k) dx and types the antiderivative in x in one algebraic box.
STRUCTURE: One part.
RANDOMIZATION: `power_x` is an integer from 2 to 5 and `coeff_const` from 1 to 9.
ANSWER TESTS: The Int test in x against the antiderivative + c, with its own messages turned off: any antiderivative with a constant of integration (expanded or as (x^n+k)^2/(2n)) is accepted.
FEEDBACK: An answer meant to stand for differentiating gets 0. A missing constant gets 0. The answer left in u, u^2/(2n) + c, gets 0. Each has a message. The worked solution sets u = x^n + k, substitutes, integrates and substitutes back.
KEYWORDS: integration by substitution; power rule; constant of integration, u-substitution, indefinite integral, polynomial, substitution method, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
