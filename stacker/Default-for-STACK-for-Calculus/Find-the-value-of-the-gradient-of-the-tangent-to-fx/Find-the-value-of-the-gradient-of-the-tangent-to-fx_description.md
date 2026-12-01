GOAL: The student differentiates x·arctan(x) and gives the exact gradient of its tangent at a given point.
DESCRIPTION: The student sees f(x) = x arctan(x) and gives f'(a) at x = a (a = k/10, shown as a fraction) in exact form, in terms of arctan with simplified fractions. One algebraic box.
STRUCTURE: One part, one box, one tree `prt1` with two nodes.
RANDOMIZATION: `aa` is a whole number from 1 to 8 divided by 10. The function is fixed.
ANSWER TESTS: The right answer is arctan(a) + 1/(a^2 + 1). Node 0 compares `ans1` with it by algebraic equivalence. Node 1 would give full marks for the value to 2 decimal places (NumDecPlaces), but the input refuses decimals, so no student can reach it.
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution derives d/dx arctan x = 1/(1+x^2) by implicit differentiation from tan y = x and sec^2 y = 1 + tan^2 y. Then it applies the product rule and substitutes the point.
KEYWORDS: derivative of arctan, implicit differentiation, product rule, gradient of a tangent, exact values, gradient, tangent, slope, derivative, arctan, inverse tangent, product rule, implicit differentiation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
