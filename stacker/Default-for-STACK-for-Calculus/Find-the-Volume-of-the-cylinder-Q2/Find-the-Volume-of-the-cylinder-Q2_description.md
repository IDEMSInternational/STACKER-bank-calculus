GOAL: The student uses shells to find the volume when the region under y = 1/(kx) between two vertical lines turns about the y-axis.
DESCRIPTION: The student finds the volume of the solid made by rotating the region bounded by y = 1/(kx), x = p, x = q and the x-axis about the y-axis, using the method of cylinders. A JSXGraph sketch shades the region. The answer goes in one algebraic box, with decimals refused.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `coef_x` (k) is drawn from 1..3. `lower_limit` is 1/2, 1/3, 1/4 or 1 (from 1/(1..4)), and `upper_limit` is `lower_limit` plus 1..3.
ANSWER TESTS: V = 2π∫ x·1/(kx) dx = 2π(q − p)/k, any equivalent exact form (AlgEquiv).
FEEDBACK: An answer equal to the antiderivative of 1/(kx) gets 0 and is told the limits were not used. A second node is meant to catch swapped limits but tests the same expression again. The worked solution repeats the sketch, gives V = 2π∫ x f(x) dx, simplifies the integrand to a constant and evaluates. The penalty is 0.1 per extra try.
KEYWORDS: volumes of revolution; shell method about the y-axis; definite integrals; integrating a constant, volume of revolution, shell method, cylindrical shells, rotate about y-axis, reciprocal function, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
