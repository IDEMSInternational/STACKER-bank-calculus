GOAL: The student finds the inverse of g(x) = A·ln(Bx + C), using the exponential.
DESCRIPTION: The student sees g(x) = A ln(Bx + C), for example 7 ln(5x + 6), and types g^(-1)(x) in one algebraic box. The text says ln is typed log. The expected answer is (e^(x/A) - C)/B.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `coeff_log` (A) is a whole number from 5 to 9, `coeff_x` (B) from 4 to 9 and `const` (C) from 6 to 8.
ANSWER TESTS: `ans1` is compared with `sol4` = (e^(x/A) - C)/B by algebraic equivalence. Decimals are refused.
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution sets y = g(x), divides by A, exponentiates and solves for x. Then it swaps x and y.
KEYWORDS: inverse functions, natural log and exponential as inverses, rearranging equations, inverse function, logarithm, natural log, ln, exponential, rearrange

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
