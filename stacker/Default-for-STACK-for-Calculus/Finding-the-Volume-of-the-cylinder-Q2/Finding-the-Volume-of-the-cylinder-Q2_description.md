GOAL: The student uses cylindrical shells to find the exact volume when the region under 1/(kx) between two vertical lines is turned about the y-axis.
DESCRIPTION: The student is given y = 1/(kx), the lines x = a and x = b, and the x-axis, and asked for the volume when this region is turned about the y-axis, using cylinders. They enter an exact value in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with three nodes.
RANDOMIZATION: `coef_x` is an integer from 1 to 4. `lower_limit` is 1, 1/2, 1/3 or 1/4. `upper_limit` is an integer from 1 to 4. There is no condition that the upper limit exceeds the lower one.
ANSWER TESTS: The answer is 2*pi*(b - a)/k, exact in any equivalent form; floats are forbidden.
FEEDBACK: Two nodes, both comparing with int(f_x,x) = log(x)/k, are meant to catch "no limits applied" and "limits swapped". Both score 0. The worked solution plots the curve, recalls V = 2*pi times the integral of x*f(x) from a to b, integrates, and gives the volume.
KEYWORDS: shell method for volumes of revolution; definite integrals; exact answers in terms of pi, volume of revolution, cylindrical shells, shell method, y-axis, reciprocal function, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
