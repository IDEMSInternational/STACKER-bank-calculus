GOAL: The student differentiates the base-10 logarithm of a rational function and gives the exact value of the derivative at a given point.
DESCRIPTION: The student sees y = log_10(x^a/(1 + x^2)) and gives dy/dx at x = k/10 (shown as a fraction such as 3/10 or 1/2) in exact form using ln. The text says ln is typed log. One algebraic box.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `aa` (the power) is 2 or 3. `bb`, the point, is a whole number from 1 to 8 divided by 10.
ANSWER TESTS: `ans1` is compared with `ta`, the exact derivative at x = bb, by algebraic equivalence, so any equivalent exact form is accepted. Decimals are refused, which enforces "exact".
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution differentiates the inner quotient by the quotient rule. It then derives d/dx log_10 x = 1/(x ln 10) by implicit differentiation, combines the two by the chain rule and substitutes the point.
KEYWORDS: logarithm base 10, derivative of a logarithm, chain rule, quotient rule, implicit differentiation, exact values with ln, derivative, logarithm, log base 10, quotient rule, chain rule, exact value, ln 10

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
