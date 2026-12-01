GOAL: Find, by washers about the x-axis, the volume of the region between cos(x/2) and sin(x/2) from 0 to pi/2, pi/4 or pi/6.
DESCRIPTION: The curves are y = sin(x/2) and y = cos(x/2) on [0, pi/m], with a JSXGraph figure of the region. The student types the volume in one algebraic box. The answer is pi sin(pi/m).
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `aa` (m) is 2, 4 or 6.
ANSWER TESTS: The key `ta`, the integral of pi(cos^2(x/2) - sin^2(x/2)) from 0 to pi/m, is compared with AlgEquiv, and floats are not allowed.
FEEDBACK: Right or wrong only. The worked solution reduces the integrand to pi cos x with the double-angle identity, integrates, and evaluates sin(pi/m).
KEYWORDS: washer method, double angle identity for cosine, integral of cosine, exact values of sine, washer method, volume of revolution, sine and cosine, double angle identity, trigonometric region, x-axis

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
