GOAL: Show from the definition that a two-variable polynomial is differentiable, by finding Δz, the partials, the error terms E1 and E2, and their limits.
DESCRIPTION: The definition of differentiability (Δz = dz + E1 dx + E2 dy, with E1, E2 → 0) is shown for f = a x y + 3y^2. The student types f(x+dx, y+dy) and Δz, then f_x and f_y, then E1 and E2, then the two limits: eight algebraic boxes.
STRUCTURE: Three steps shown together. The paired boxes (f_x/f_y, E1/E2, the two limits) share one tree each (`prt3`, `prtA`, `prtB`); `prt1` and `prt2` mark the first two boxes. Each box is marked against a teacher value.
RANDOMIZATION: Only `aa` is random, a nonzero integer from -5 to 5. The rest of f (3y^2) is fixed.
ANSWER TESTS: All AlgEquiv. f(x+dx, y+dy) expanded; Δz = `ta_1` - f; f_x = a y and f_y = a x + 6y; E1 = `ta_5` (= a·dx) and E2 = `ta_6` (= 3·dy); both limits 0.
FEEDBACK: `prt1` has a node for typing the unshifted f, but its message "You should include dx and dy" is attached to the false branch, so it shows for any other wrong answer and not for that one. The other trees are right or wrong only. The worked solution repeats the definition and lists the results.
KEYWORDS: definition of differentiability for two variables; increment and total differential; partial derivatives; limits in two variables, differentiability, two variables, increment, total differential, error terms, limits, partial derivatives

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
