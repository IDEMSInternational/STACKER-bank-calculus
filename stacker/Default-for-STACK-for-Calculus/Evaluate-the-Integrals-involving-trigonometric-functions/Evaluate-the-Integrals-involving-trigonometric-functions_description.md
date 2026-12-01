GOAL: The student evaluates a definite integral of k cos^3(a w) sin^5(a w), with limits that are multiples of pi, by substitution and the identity cos^2 = 1 - sin^2.
DESCRIPTION: The student evaluates the integral of k cos^3(a w) sin^5(a w) dw between two limits built from pi, for example from pi to 5pi/2, where a is a half-integer. There is one algebraic box for the exact value.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `coef_w` is a half-integer from 1/2 to 19/2 and `coef_func` is an integer from 1 to 10. `lower_limit` is one of 0, pi, 2pi, 3pi and 4pi. A value is drawn from pi, 2pi, 3pi/2, 4pi/3, 4pi and 12pi; if it is not above the lower limit it is drawn once more, and then pi is added to give `upper_limit`.
ANSWER TESTS: The exact value (from sin^6/6 - sin^8/8 evaluated at the limits), accepted in any algebraically equivalent form.
FEEDBACK: Three mistakes each get 0.5 marks. An antiderivative with a constant, given instead of a number. The value with the limits swapped (a sign error). The right value with + c added. Each has its own message. The worked solution substitutes u = a w and then v = sin u, uses cos^2 = 1 - sin^2, integrates v^5 - v^7, and evaluates the result at the limits.
KEYWORDS: trigonometric integrals; Pythagorean identity; u-substitution; definite integrals, trigonometric integral, odd power of cosine, cos^3 sin^5, definite integral, substitution, limits in pi

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
