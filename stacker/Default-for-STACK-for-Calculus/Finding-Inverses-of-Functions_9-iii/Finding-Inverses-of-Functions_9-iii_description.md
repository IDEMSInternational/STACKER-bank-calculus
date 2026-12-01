GOAL: The student finds the inverse of h(x) = (p + q e^x)/(r - s e^x) by isolating e^x and taking the natural log.
DESCRIPTION: The student sees h(x) = (p + q e^x)/(r - s e^x), for example (2 + 7e^x)/(4 - 6e^x), and types h^(-1)(x) in one algebraic box. The text says ln is typed log. The expected answer is ln((r x - p)/(q + s x)).
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `const_1` (p) is 2 or 3 and `const_2` (q) is from 5 to 9. `const_3` (r) is from p to p + 3, and `const_4` (s) = r + p.
ANSWER TESTS: `ans1` is compared with `sol_y` = log((x·const_3 - const_1)/(const_2 + const_4·x)) by algebraic equivalence. Decimals are refused.
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution clears the denominator, collects the e^x terms, factors, divides, takes logs and swaps x and y.
KEYWORDS: inverse functions, rearranging rational equations, factoring, natural log and exponential as inverses, inverse function, exponential, rational function, natural log, ln, rearrange

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
