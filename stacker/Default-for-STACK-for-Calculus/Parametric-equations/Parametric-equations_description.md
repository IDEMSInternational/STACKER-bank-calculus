GOAL: The student finds the two stationary points of the parametric curve x = a t^2, y = t^3 - b t by setting dy/dx to zero.
DESCRIPTION: For x = a t^2 and y = t^3 - b t (for example a = 4, b = 9), the student gives the coordinates of two stationary points, in four algebraic boxes (x and y of each point). Decimals are refused.
STRUCTURE: There are two points, each with an x and a y box and one tree per box. The points may be given in either order. `prt3` and `prt4` first check that the second point's y differs from the first's.
RANDOMIZATION: `aa` is drawn from 2 to 9, and `bb` is one of 6, 9, 15, 18, 21 or 24, so b/3 is a whole number and t = ±√(b/3).
ANSWER TESTS: Both x coordinates are a b/3. The y coordinates are ±(2b/3)√(b/3), accepted in either order. All use algebraic equivalence.
FEEDBACK: The second point scores 0 for both its coordinates if its y equals the first point's y, with the message "The points are not the same, they are distinct." The worked solution differentiates both coordinates, solves 3t^2 - b = 0, and substitutes each t. The penalty is 0.1 a try.
KEYWORDS: parametric differentiation; chain rule; stationary points; surds, parametric equations, stationary points, dy/dx, parametric derivative, cubic, turning points

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
