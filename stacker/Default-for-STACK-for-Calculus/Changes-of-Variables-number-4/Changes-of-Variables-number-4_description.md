GOAL: The student finds the boundary equation of an elliptical region after the scaling x = a u, y = b v.
DESCRIPTION: The student is told R is the region inside x^2/deno_4 + y^2/deno_36 = radius_1 and asked for the region obtained by the transformation x = a u, y = b v. One algebraic box takes an equation in u and v.
STRUCTURE: One part.
RANDOMIZATION: `deno_4` is one of 4, 9, 16, 25, 36; `deno_36` one of 36, 49, 64, 81; `radius_1` an integer from 1 to 5; `a` an integer from 2 to 5; `b` an integer from 1 to 5.
ANSWER TESTS: The equation a^2 u^2/deno_4 + b^2 v^2/deno_36 = radius_1 (`ta1`), compared by algebraic equivalence.
FEEDBACK: Substituting without squaring (a u/deno_4 + b v/deno_36 = radius_1) scores 0 with "the values should be squared"; squaring only the coefficients (a^2 u/deno_4 + ...) scores 0 with "square the whole value". The worked solution substitutes and then says the boundary becomes the unit circle.
KEYWORDS: change of variables; substitution into an ellipse equation; squaring products, change of variables, transformation, ellipse, region, substitution, u v coordinates, double integrals

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
