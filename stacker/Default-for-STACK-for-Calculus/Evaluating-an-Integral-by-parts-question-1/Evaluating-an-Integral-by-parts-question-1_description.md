GOAL: The student works through integration by parts one step at a time for a polynomial times a cosine, then gives the antiderivative.
DESCRIPTION: The student evaluates the integral of (u)*cos(aa*bb - aa*x), where u is bb*x^aa or aa+bb*x. The text recalls the formula, then asks in turn for u, dv, v, uv and the integral of v du, and finally for the whole integral. There are six algebraic boxes.
STRUCTURE: Six boxes shown together, each with its own one-node PRT. None of the steps is marked from another.
RANDOMIZATION: `aa` is drawn from 1 to 4, and `bb` = aa+2. u is chosen at random, with equal chance, between bb*x^aa and aa+bb*x.
ANSWER TESTS: u, dv (cos(aa*bb - aa*x), without dx), v (the sine antiderivative), uv and the integral of v du are each compared by AlgEquiv against the model value. So v and the integral of v du must be given without a constant, and exactly as the question chose them. The final answer uses the Int test with respect to x against `ta`, so any antiderivative with a constant counts.
FEEDBACK: The final box says "Correct!" when right. Any wrong final answer gets "You seem to have picked your u incorrectly". The step boxes are right or wrong only. The worked solution picks u and dv, computes du and v, applies the formula, and gives the result.
KEYWORDS: integration by parts formula; choosing u and dv; antiderivative of cos of a linear expression; derivative of a polynomial; constant of integration, integration by parts, scaffolded steps, u and dv, polynomial times cosine, trigonometric, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
