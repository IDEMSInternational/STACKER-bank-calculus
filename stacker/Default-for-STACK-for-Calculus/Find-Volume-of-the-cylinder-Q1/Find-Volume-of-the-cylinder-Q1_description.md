GOAL: The student uses cylindrical shells to find the volume when the region between x = (y−r)²/k and the two axes turns about the x-axis.
DESCRIPTION: The student finds the volume of the solid made by rotating the region bounded by kx = (y−r)², the x-axis and the y-axis about the x-axis, using the method of cylinders. A JSXGraph sketch shades the region. The answer goes in one algebraic box, with decimals refused.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `coeff_x` (k) is drawn from 1..3 and `root` (r) from 1..5.
ANSWER TESTS: V = 2π∫₀^r y(y−r)²/k dy = πr⁴/(6k), any equivalent exact form (AlgEquiv).
FEEDBACK: Two nodes compare the answer with an antiderivative left unevaluated and with a "reversed limits" value. Both score 0 and show no message, so the student only learns right or wrong. The worked solution gives the shell formula V = 2π∫ y f(y) dy, sets a = 0, b = r, expands, integrates and evaluates. The penalty is 0.1 per extra try.
KEYWORDS: volumes of revolution; method of cylindrical shells; intercepts with the axes; definite integrals of polynomials, volume of revolution, shell method, cylindrical shells, rotate about x-axis, definite integral, solid

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
