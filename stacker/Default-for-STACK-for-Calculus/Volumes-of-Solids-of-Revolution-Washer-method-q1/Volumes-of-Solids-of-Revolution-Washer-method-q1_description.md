GOAL: Find, by washers, the volume when the region between y = x^2 + k and y = x + k + 2 is turned about the x-axis.
DESCRIPTION: The student sees the two curves and a JSXGraph sketch of the region, with both intersection points labelled. They type the volume, exact or to 2 decimal places, in one algebraic box. The curves meet at x = -1 and x = 2.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `const1` (k) is 1 to 3, and `const2` = k + 2.
ANSWER TESTS: The key is pi times the integral of (x + k + 2)^2 - (x^2 + k)^2 from -1 to 2. The exact value is accepted with AlgEquiv, and a decimal right to 2 places with NumDecPlaces, both for full marks.
FEEDBACK: Praise for a correct 2-place decimal; otherwise right or wrong only. The worked solution finds the intersections, sets up the washer integral with the line as the outer radius, expands, integrates and evaluates, giving the exact value and the decimal.
KEYWORDS: washer method, intersection of two curves, outer and inner radius, definite integrals of polynomials, volume of revolution, washer method, solid of revolution, x-axis, parabola and line, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
