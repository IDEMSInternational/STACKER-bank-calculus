GOAL: The student uses cylindrical shells to find the volume made by turning the region between a downward parabola and a line about the y-axis, rounded to 3 decimal places.
DESCRIPTION: The student is given y = c + bx - x^2 and the line x/d + y = c, with a JSXGraph plot of both curves. They must find the volume of the solid formed when the region between them is turned about the y-axis, and enter it to 3 decimal places in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with a single node.
RANDOMIZATION: `const` is an integer from 3 to 7, `coeff_x` is 2 or 3, and `denom` is an integer from -5 to 20, never 0. The curves meet at x = 0 and x = `coeff_x` + 1/`denom`, which is always positive, and on that interval the parabola is always above the line.
ANSWER TESTS: The answer is 2*pi times the integral from 0 to `ulim` of x times (parabola minus line), rounded to 3 decimal places (`ta`). AlgEquiv compares it with the rounded float, so only that exact 3-decimal value is accepted. An exact form with pi, or a value with fewer or more correct decimals, does not match.
FEEDBACK: The tree recognises no mistakes: 1 if right, 0 otherwise, with a 0.1 penalty for each wrong try. The worked solution repeats the graph, sets up 2*pi times the integral of x(f(x) - g(x)) from 0 to the upper limit, expands the integrand, integrates, and gives the rounded volume.
KEYWORDS: shell method for volumes of revolution; intersection points of two curves; definite integrals of polynomials; rounding to decimal places, volume of revolution, cylindrical shells, shell method, y-axis, parabola, line, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
