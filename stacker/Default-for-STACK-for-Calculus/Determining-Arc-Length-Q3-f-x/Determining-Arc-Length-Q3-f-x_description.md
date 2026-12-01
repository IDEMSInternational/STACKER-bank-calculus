GOAL: The student finds, to two decimal places, the length of y = a x^(3/2) or y = a x^2 between two values of x using the arc length integral.
DESCRIPTION: The student is given y = f(x), one of four power curves, on an interval of x and asked for its length L correct to two decimal places, in one numerical box.
STRUCTURE: One box, one tree (`prt1`).
RANDOMIZATION: `functx` is drawn from `coef1`*x^(3/2), `coef1`*x^2, (`const`/`coef1`)*x^(3/2) and (`const`/`coef1`)*x^2, with `coef1` from 1 to 9 and `const` from 1 to 4; `lower_x` is from 1 to 3 and `upper_x` is 2 to 5 more.
ANSWER TESTS: L = the definite integral of sqrt(1 + (dy/dx)^2) rounded to 2 decimal places (`ta1`), compared with algebraic equivalence, so the student's number has to match the rounded value.
FEEDBACK: Two mistake nodes scoring 0 (integrating instead of differentiating; reversed limits). The worked solution gives dy/dx, ds, the antiderivative and the value.
KEYWORDS: arc length formula, derivatives of powers, definite integrals, numerical rounding, arc length, length of a curve, definite integral, sqrt(1+(dy/dx)^2), power function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
