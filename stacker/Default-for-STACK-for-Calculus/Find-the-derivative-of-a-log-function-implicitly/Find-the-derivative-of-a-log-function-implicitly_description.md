GOAL: The student differentiates a logarithm with a whole-number base, y = log_a(b·x^c), and the worked solution does it by implicit differentiation.
DESCRIPTION: The student sees y = log_a(b x^c), for example y = log_5(3x^2), and types y' in one algebraic box. The text says how to type ln (log(a*x)) and log base a (lg(b*x,a)). The expected answer simplifies to c/(x ln a).
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: The base `aa` is a whole number from 2 to 9, the coefficient `bb` from 2 to 7 and the power `cc` is 2 or 3. No condition on the draw.
ANSWER TESTS: `ans1` is compared with `ta` = cc/(x·ln(aa)) by algebraic equivalence, so any equivalent form gets the mark, including an unsimplified b·c·x^(c-1)/(b·x^c·ln a). Decimals are refused.
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution rewrites y = log_a(bx^c) as a^y = bx^c, differentiates both sides, substitutes back and simplifies to c/(x ln a).
KEYWORDS: logarithms with any base, implicit differentiation, derivative of a^y, chain rule, simplifying, derivative, logarithm, log base a, implicit differentiation, natural log, chain rule

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
