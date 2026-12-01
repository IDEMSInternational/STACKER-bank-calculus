GOAL: The student differentiates a sum of a constant, an exponential, a power and x^(1/x), using logarithmic differentiation for the last term.
DESCRIPTION: The student sees f(x) = π^a + b^x + x^c + x^(1/x), for example π^2 + 3^x + x^4 + x^(1/x), and types f'(x) in one algebraic box.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `aa` is 2 or 3 (the power of π), `bb` is one of 2, 3, 4, 5 (the base of the exponential) and `cc` is one of 2, 3, 4 (the power of x).
ANSWER TESTS: `ans1` is compared with `ta` = diff(fx,x) by STACK's Diff test with respect to x. That test accepts any algebraically equivalent form, and it can also tell when a student appears to have integrated instead of differentiated. Decimals are refused.
FEEDBACK: The question adds no mistakes of its own: a right answer gets 1 and anything else 0, plus whatever message the Diff test gives. Each wrong try costs a penalty of 0.1. The worked solution takes the terms one at a time: π^a is a constant, b^x by taking logs, x^c by the power rule, and x^(1/x) by logarithmic differentiation. Then it adds up the four results.
KEYWORDS: derivative of a constant, derivative of b^x, power rule, logarithmic differentiation, product rule, sum rule, derivative, logarithmic differentiation, exponential, x^(1/x), implicit differentiation, power rule

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
