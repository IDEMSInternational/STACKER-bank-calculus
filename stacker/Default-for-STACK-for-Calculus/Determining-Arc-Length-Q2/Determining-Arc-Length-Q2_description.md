GOAL: The student computes, to two decimal places, the length of a curve x = k(c+y)^2 between two values of y, using a tangent substitution and the integral of sec cubed.
DESCRIPTION: The student is shown the curve written as f(y) = k(c+y)^2 for y between two integers and asked for its length L correct to two decimal places, in one numerical box.
STRUCTURE: One box, one tree (`prt1`).
RANDOMIZATION: `coef1` is an integer from 1 to 9 and `const` from 1 to 4; `lower_y` is from 2 to 6 and `upper_y` is 2 to 4 more than `lower_y`.
ANSWER TESTS: L = (1/(2k)) times the integral of sec^3 between the substituted angles, rounded to 2 decimal places (`ta_1`); the first node compares with algebraic equivalence, so in practice the student's number has to match the rounded value exactly.
FEEDBACK: Two mistake nodes, both scoring 0: one for integrating the curve's equation instead of differentiating it, one for reversing the limits of integration. A long worked solution derives ds, makes the substitution y = tan(theta)/(2k) - c, converts the limits and reduces to the integral of sec^3.
KEYWORDS: arc length formula in terms of y, derivatives, trigonometric substitution, integral of sec^3, definite integrals, arc length, curve length, trigonometric substitution, secant cubed, definite integral, dx/dy

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
