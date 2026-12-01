GOAL: Find, by washers about the x-axis, the exact volume of the region between 2 - x^2 and sqrt(c - x^2) over [-sqrt(c), sqrt(c)].
DESCRIPTION: The curves are f(x) = 2 - x^2 and g(x) = sqrt(c - x^2), with x running from -sqrt(c) to sqrt(c). The student types the exact volume of revolution about the x-axis in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `const2` (c) is 1, 1/4, 1/9 or 1/16.
ANSWER TESTS: The key is the integral of pi((2 - x^2)^2 - (c - x^2)) over the interval, for example 22 pi/5 when c = 1. It is compared with AlgEquiv, and floats are not allowed.
FEEDBACK: Right or wrong only. The worked solution sets up the washer integral, squares both radii, expands and evaluates.
KEYWORDS: washer method, squaring a square-root function, definite integrals of polynomials, exact answers with pi, washer method, volume of revolution, x-axis, square root function, exact volume, definite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
