GOAL: The student computes, to two decimal places, the length of y = k(c+x)^(3/2) when the range is given in y, first turning the y bounds into x bounds.
DESCRIPTION: The student is given y = k(c+x)^(3/2) for y between two integers and asked for the arc length L rounded to 2 decimal places, in one algebraic box.
STRUCTURE: One box, one tree (`prt1`).
RANDOMIZATION: `coef1` is an integer from 1 to 7 and `const` from 1 to 3; `lower_y` is 1, 4 or 7 and `upper_y` is 15, 18, 21 or 24.
ANSWER TESTS: L = the integral of sqrt(1 + (dy/dx)^2) dx between x1 = (y1/k)^(2/3) - c and x2 = (y2/k)^(2/3) - c, rounded to 2 decimal places (`ta`), compared with algebraic equivalence.
FEEDBACK: Node 1 (score 0): the student integrated the function instead of differentiating it. Node 2 (score 0.5): the limits were reversed. The worked solution converts the bounds, simplifies ds and evaluates the integral.
KEYWORDS: arc length formula, chain rule, solving for x from y, definite integrals, rounding, arc length, curve length, limits in y, change of bounds, definite integral, 3/2 power

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
