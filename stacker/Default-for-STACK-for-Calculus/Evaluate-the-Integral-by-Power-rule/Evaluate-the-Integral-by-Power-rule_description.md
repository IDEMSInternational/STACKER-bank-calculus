GOAL: The student finds the antiderivative of xⁿ for a small positive integer n.
DESCRIPTION: Evaluate ∫ xⁿ dx. There is one algebraic box, and the expected answer is xⁿ⁺¹/(n+1) + c.
STRUCTURE: One part.
RANDOMIZATION: `rdm` (n) is an integer from 2 to 5.
ANSWER TESTS: Int test against int(p, x) + c. Any antiderivative with a constant counts.
FEEDBACK: If the answer differentiates to (n+1)·xⁿ, that is, xⁿ⁺¹ without dividing, the student gets 0 and a reminder of the power rule. Penalty 0.1. The worked solution applies the rule with the drawn n.
KEYWORDS: power rule for integration; constant of integration, power rule, indefinite integral, monomial, x^n, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
