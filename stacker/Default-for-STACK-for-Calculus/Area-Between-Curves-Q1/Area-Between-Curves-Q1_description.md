GOAL: The student finds the area enclosed by y = 1/(x+k), y = (x+k)^2 and two vertical lines, splitting the integral where the curves cross.
DESCRIPTION: The student is given y = 1/(x+k), y = (x+k)^2, x = x1 (a negative fraction) and x = x2 (a whole number), with a JSXGraph sketch of the region. There is one algebraic box for the area, and floats are allowed.
STRUCTURE: One part, one box, one tree with three nodes.
RANDOMIZATION: `const` (k) is 1 to 3, `x_1` = −(3 to 5)/(2 to 3) and `x_2` is 1 to 3.
ANSWER TESTS:
- The key `Area` is the integral of 1/(x+k) − (x+k)^2 from x1 to the crossing point x = 1 − k, plus the integral of (x+k)^2 − 1/(x+k) from there to x2.
- It is exact, with logs, and tested with AlgEquiv, so a decimal answer appears not to match.
FEEDBACK: Two mistake nodes, both scoring 0 with no message, and a worked solution that finds the crossing point and splits the integral. The nodes are meant to catch "antiderivative without limits" and "limits reversed", but they are built from `area`, which is not defined.
KEYWORDS: area between curves; intersection of curves; definite integrals; absolute value of a difference of functions, area between curves, intersection point, reciprocal, quadratic, vertical lines, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
