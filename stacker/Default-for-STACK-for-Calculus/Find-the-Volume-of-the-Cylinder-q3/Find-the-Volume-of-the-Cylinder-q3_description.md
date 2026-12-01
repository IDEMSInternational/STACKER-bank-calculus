GOAL: The student uses shells to find the volume when the region between x = y² − a and x = b − ky turns about a horizontal line y = c.
DESCRIPTION: The student finds the volume of the solid made by rotating the region bounded by x = y² − a and x = b − ky about the line y = c (below the x-axis), using the method of cylinders. A sketch is meant to show the region. The answer goes in one algebraic box, with decimals refused.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `const_1` (a) and `const_2` (b) are drawn from 1..6, `coeff_y` (k) from 1..4 and `line_x` (c) from −9..−2. There is no condition linking the line to the region.
ANSWER TESTS: The key is the absolute value of 2π∫(y − c)(y² + ky − a − b) dy between the two intersection values of y. It is accepted in any equivalent exact form (AlgEquiv).
FEEDBACK: An unevaluated antiderivative and swapped limits each get 0 with a message. A value with "+c" added gets 0.5 and the message that a constant of integration was added. The worked solution finds the intersections, sets the radius y − c and the width, integrates, and takes the absolute value because the width is negative. The penalty is 0.1 per extra try.
KEYWORDS: volumes of revolution; shell method about a line; intersection of curves; solving quadratics; definite integrals; volume as a positive quantity, volume of revolution, shell method, rotate about a line, region between curves, cylindrical shells, intersection

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
