GOAL: The student finds the absolute maximum and minimum of y^2 + k z on the sphere x^2 + y^2 + z^2 = d by Lagrange multipliers, through guided steps and the two cases y = 0 and λ = 1.
DESCRIPTION: The student completes a guided solution with 17 boxes:
- Two dropdowns: the region is "compact", and by the Extreme Value Theorem the function "has absolute extrema".
- The four Lagrange equations f_x = λ g_x, f_y = λ g_y, f_z = λ g_z and the constraint, typed as equations.
- From the second equation, y = 0 (case 1) or λ = 1 (case 2).
- Case 1: z = ±√d and the two points (0, 0, ±√d), typed as 3×1 matrices.
- Case 2: z = k/2, y = ±√(d - k^2/4) and the two points.
- The absolute maximum and the absolute minimum.
STRUCTURE: There are 17 boxes and 15 trees, shown together as one worked page. Each tree marks its own box, except `prt8` and `prt12`, which each mark a pair of points as a set, in any order.
RANDOMIZATION: The coefficient `f` (k above) is drawn from -10 to -5. d = `p_sq`*`b`, where `p_sq` is the square of a whole number from 10 to 15 and `b` is 1, 4 or 9. So √d is a whole number. `a` and `c` are drawn but never used. The dropdown options are shuffled.
ANSWER TESTS: Every algebraic and matrix box uses algebraic equivalence, and decimals are refused. The maximum is d + k^2/4, at (0, ±√(d - k^2/4), k/2). The minimum is k√d (negative), at (0, 0, √d). The point pairs are compared as sets.
FEEDBACK: Named mistakes worth 0, each with a message:
- the y equation typed in place of the x equation, or the x equation in place of the y equation;
- the y equation in place of the z equation;
- the z equation in place of the constraint;
- the minimum given as the maximum, or the reverse.
The worked solution goes through every step and evaluates f at the four points. The penalty is 0.1 a try.
KEYWORDS: Lagrange multipliers; partial derivatives; extreme value theorem; compact sets; solving systems of equations, Lagrange multipliers, constrained optimisation, sphere constraint, absolute extrema, extreme value theorem, compact region, three variables

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
