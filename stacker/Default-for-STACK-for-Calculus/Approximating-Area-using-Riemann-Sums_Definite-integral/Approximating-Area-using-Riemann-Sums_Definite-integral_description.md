GOAL: The student approximates the area under a curve with left and right Riemann sums, then evaluates the definite integral, each to 2 decimal places.
DESCRIPTION: The student is given f(x), for example x^2/25 + 7/10, an interval [L, R] and n rectangles, with a JSXGraph plot of the curve. Three algebraic boxes (floats allowed) ask for:
- the left-endpoint sum A_L to 2 dp;
- the right-endpoint sum A_R to 2 dp;
- the integral to 2 dp. Its printed limits are always 2 and 10, whatever the interval.
STRUCTURE: Three boxes shown together, each with its own single-node tree, marked independently.
RANDOMIZATION:
- f is one of four families: x^2/aa + bb/10; x/dd + cc; x^2/ee + x/ff + 1/10; x^3/gg + x/hh + 1/jj. Each family has its own random whole-number coefficients, and `jj` is 0 to 19.
- n is 3, 4 or 5, the width is 1 or 2, L is 1 to 4, and R = L + n·width.
ANSWER TESTS: Each key is rounded to 2 dp and tested with AlgEquiv, so the value must match exactly to 2 dp, with no tolerance.
FEEDBACK: 1 or 0 per box, with no messages. The worked solution gives Δx, sketches of the left and right rectangles, the sums term by term, and the integral.
KEYWORDS: Riemann sums; left and right endpoints; subinterval width; definite integrals of polynomials; rounding, Riemann sum, left endpoint, right endpoint, rectangles, area under a curve, definite integral, approximation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
