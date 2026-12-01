GOAL: The student integrates a polynomial times the cosine of a linear expression by parts.
DESCRIPTION: The student evaluates the integral of (u)*cos(aa*bb - aa*x), where u is bb*x^aa or aa+bb*x, and types the antiderivative with its constant into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `aa` is drawn from 1 to 4, and `bb` = aa+2. u is chosen at random, with equal chance, between bb*x^aa and aa+bb*x.
ANSWER TESTS: The answer is `ta`, Maxima's expanded integral plus `c`. The Int test with respect to x (quiet), so any antiderivative with a constant counts.
FEEDBACK: A correct antiderivative with no constant gets 0 and a reminder to add the constant. The worked solution picks u and dv, computes du and v, applies the formula, and gives the result.
KEYWORDS: integration by parts; choosing u and dv; antiderivative of cos of a linear expression; repeated parts for higher powers; constant of integration, integration by parts, polynomial times cosine, trigonometric, indefinite integral, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
