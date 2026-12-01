GOAL: The student finds the area between two sideways parabolas x = f(y) and x = g(y) over a band of y values by integrating their difference with respect to y.
DESCRIPTION: The student finds the area of the region bounded by x = `const1` + y^2, x = `const2` - y^2, y = `y_1` and y = `y_2`, and types one exact value in an algebraic box.
STRUCTURE: A single part, `ans1`, marked by `prt1`.
RANDOMIZATION: `const1` is an integer from 8 to 12 and `const2` from -8 to -4, so the curves never meet. `y_1` is from -8 to -4 and `y_2` from 8 to 12.
ANSWER TESTS: The integral from `y_1` to `y_2` of (`const1` - `const2` + 2y^2) dy, by algebraic equivalence. Decimals are not allowed, so the value must be exact (often a fraction).
FEEDBACK: An antiderivative typed without putting in the limits gets 0.25, with a note. The negative of the area (limits swapped) gets 0.25, with a note. Anything else gets 0. Penalty 0.1. The worked solution states the area formula for regions between x = f(y) and x = g(y), sets up the integral, integrates and evaluates.
KEYWORDS: definite integrals; area between curves; integration with respect to y; antiderivatives of polynomials, area between curves, integrate with respect to y, definite integral, parabola, horizontal strips

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
