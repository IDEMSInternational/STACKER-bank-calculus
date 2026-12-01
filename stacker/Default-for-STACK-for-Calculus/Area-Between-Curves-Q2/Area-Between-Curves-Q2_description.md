GOAL: The student finds the area between two sideways parabolas and two horizontal lines, integrating with respect to y.
DESCRIPTION: The student is asked for the area of the region bounded by x = c1 + y^2, x = c2 − y^2, y = y1 and y = y2, for example x = 10 + y^2, x = −6 − y^2, y = −5, y = 9. There is one algebraic box, and floats are forbidden.
STRUCTURE: One part, one box, one tree with three nodes.
RANDOMIZATION: `const1` is 8 to 12, `const2` −8 to −4, `y_1` −8 to −4 and `y_2` 8 to 12. The first curve is always to the right of the second.
ANSWER TESTS: The exact value of ∫ from y1 to y2 of (c1 − c2 + 2y^2) dy, tested with AlgEquiv.
FEEDBACK:
- The antiderivative with no limits gets 0.25 and "integrated correctly but did not input the limits".
- The negative of the area (limits swapped) gets 0.25 and a note that the limits are interchanged.
- The worked solution recalls the formula for area with respect to y and evaluates it.
KEYWORDS: area between curves with respect to y; definite integrals of polynomials, area between curves, integrate with respect to y, horizontal strips, parabola, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
