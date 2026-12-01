GOAL: The student integrates one over the root of a perfect square minus x^2 by matching it to the inverse sine formula.
DESCRIPTION: The student evaluates ∫ dx/sqrt(a^2 − x^2) with a^2 a perfect square, for example ∫ dx/sqrt(49 − x^2), with a hint to type an inverse sine as asin(x/a), and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with one node.
RANDOMIZATION: a is an integer from 4 to 9, and `aa` = a^2.
ANSWER TESTS: The right answer is asin(x/a) + c. The Int test in x accepts any antiderivative with a constant of integration, for example −acos(x/a) + C.
FEEDBACK: No mistakes are recognised: right gets 1, otherwise 0. The Int test isn't quiet, so a missing constant shows STACK's own message. A worked solution identifies u and a and applies the formula.
KEYWORDS: standard integrals giving inverse trigonometric functions, inverse sine, identifying a and u, constant of integration, integral, inverse sine, arcsin, inverse trigonometric, formula, square root, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
