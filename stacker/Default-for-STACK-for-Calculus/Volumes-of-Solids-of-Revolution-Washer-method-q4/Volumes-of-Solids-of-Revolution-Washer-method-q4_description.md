GOAL: Find, by washers about the x-axis, the volume of the region enclosed by the line kx and the parabola nx^2.
DESCRIPTION: The curves are y = kx and y = nx^2, with a JSXGraph figure shading the region between them. The student types the volume in terms of pi (told to type `%pi`) in one algebraic box. The answer is pi times the integral of (kx)^2 - (nx^2)^2 from 0 to k/n.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `n` is 1 to 3 and `coeff_r2` (k) is 2 to 4.
ANSWER TESTS: The key `ta` is the volume above, but the tree never uses it: `prt1` compares 1 with 1.
FEEDBACK: None for the answer: every answer gets full marks. The worked solution redraws the region, sets up the washer integral from 0 to k/n, integrates and evaluates.
KEYWORDS: washer method, intersection points, outer and inner radius, integrating polynomials, answers in terms of pi, washer method, volume of revolution, line and parabola, enclosed region, x-axis, pi

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
