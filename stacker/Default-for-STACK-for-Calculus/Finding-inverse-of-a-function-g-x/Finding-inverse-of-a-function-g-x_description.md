GOAL: The student finds the value of an inverse function at one point by spotting which input gives that output, without a formula for the inverse.
DESCRIPTION: The student is given g(x) = c + kx + e^x and asked for g^(-1)(c + 1). They enter a number in one algebraic box; the answer is 0, since g(0) = c + 1.
STRUCTURE: One part, one box, one tree (`prt1`) with two nodes.
RANDOMIZATION: `const_1` is an integer from 1 to 7. `coeff_x` is an integer from 1 to 5. The answer is always 0.
ANSWER TESTS: The answer is 0, accepted in any equivalent form; floats are forbidden.
FEEDBACK: An answer equal to g(c + 1), the function applied instead of its inverse, gets 0 and a note. The worked solution says the inverse cannot be found as a formula, tries g(-2), g(-1) and g(0), finds g(0) = c + 1, and concludes g^(-1)(c + 1) = 0.
KEYWORDS: inverse functions; evaluating exponential expressions; e^0 = 1, inverse function, evaluate inverse, exponential, one-to-one, g inverse at a value

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
