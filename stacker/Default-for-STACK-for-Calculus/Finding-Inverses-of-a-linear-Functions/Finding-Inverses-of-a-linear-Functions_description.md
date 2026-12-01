GOAL: The student finds the inverse of f(x) = e^(ax+b), giving an exact answer with the natural log.
DESCRIPTION: The student sees f(x) = e^(ax + b), for example e^(3x - 5), and types f^(-1)(x) in exact form in one algebraic box. The text says ln is typed log. The expected answer is (ln x - b)/a.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `const_a` (a) is a whole number from 2 to 9. `const_b` (b) is a negative whole number from -7 to -4.
ANSWER TESTS: `ans1` is compared with `ta1` = (log(x) - const_b)/const_a by algebraic equivalence. Decimals are refused.
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution takes logs, solves the linear equation for x and swaps x and y.
KEYWORDS: inverse functions, exponential and natural log as inverses, solving linear equations, inverse function, exponential, natural log, ln, linear exponent, exact form

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
