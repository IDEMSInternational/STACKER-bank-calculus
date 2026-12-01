GOAL: The student recognises ∫ dx/sqrt(a^2 − x^2) as a standard form whose antiderivative is asin(x/a).
DESCRIPTION: The student evaluates ∫ dx/sqrt(a^2 − x^2), for example ∫ dx/sqrt(81 − x^2), with a hint to type an inverse sine as asin(x/a), and types the antiderivative in one algebraic box. Despite the title, no completing of the square is involved.
STRUCTURE: One part, one box, marked by `prt1` with two nodes.
RANDOMIZATION: `aa` is an integer from 5 to 14. `bb` (1 to 6) is drawn but unused.
ANSWER TESTS: The right answer is asin(x/a) + c. Node 0 uses AlgEquiv against that expression including c, so only that form with exactly the constant c is accepted; −acos(x/a) + c or asin(x/a) + C gets 0.
FEEDBACK: A missing constant is meant to get 0.5 with a reminder. The worked solution lists three standard inverse-trigonometric integral formulas and states the answer.
KEYWORDS: standard integrals giving inverse trigonometric functions, inverse sine, constant of integration, integral, inverse sine, arcsin, inverse trigonometric, standard form, square root, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
