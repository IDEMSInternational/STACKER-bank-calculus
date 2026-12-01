GOAL: The student finds the inverse of f(x) = c·e^(x^n), using the natural log and an n-th root.
DESCRIPTION: The student sees f(x) = c e^(x^n), for example 5e^(x^7), and types f^(-1)(x) in one algebraic box. The text says ln is typed log. The expected answer is (ln(x/c))^(1/n).
STRUCTURE: One part, one box, one tree `prt1` with two nodes.
RANDOMIZATION: `const` (c) is a whole number from 4 to 9 and `power` (n) from 6 to 8.
ANSWER TESTS: Node 0 compares `ans1` with `sol4` = (log(x/const))^(1/power) by algebraic equivalence. Node 1 also gives full marks for minus that answer. Decimals are refused.
FEEDBACK: No mistake is recognised: both signs of the root get 1 and anything else gets 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution takes the log of both sides and then the n-th root. It ends with "x = ..." instead of writing f^(-1)(x).
KEYWORDS: inverse functions, exponential and natural log as inverses, n-th roots, rearranging equations, inverse function, exponential, natural logarithm, ln, root, rearrange

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
