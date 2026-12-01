GOAL: The student finds the absolute maximum and minimum of a two-variable cubic on a closed triangle, by checking the interior critical points, the critical points on each side and the overall extremes.
DESCRIPTION: The student is given f(x,y) and the triangle's vertices A, B, C, and works through the same guided steps as the "Absolute Extrema on a Triangle's Boundary" question:
- f_x and f_y.
- Case 1 (y = 0) and case 2 (c + d x = 0) of f_y = 0, giving critical points p1 to p4. Each point goes in a column matrix, with f at the point and a true/false box for "in the triangle".
- For each side, the derivative of f restricted to that side and the side points p5 to p10, with true/false boxes and their f values.
- The global maximum and minimum.
There are about 35 boxes of the algebraic, matrix and true/false kinds. The question text was shortened here.
STRUCTURE: All boxes are shown together, each with its own one-node tree. None is marked from the student's earlier answers. The worked solution includes a JSXGraph sketch of the triangle.
RANDOMIZATION: `params` is one of 54 preset sets of coefficients and triangle vertices. Membership of each point in the triangle is computed per set.
ANSWER TESTS: AlgEquiv against each key, with the same keys as the sibling question, p1/p2 = matrix([±sqrt(-b/3*a)],[0]) among them. The global maximum and minimum are the max and min of the candidate values.
FEEDBACK: Each box scores 1 or 0. The hints are the same as the sibling's: how to get f_x and f_y, set f_x = 0, substitute into f, "sqrt(4)=+2 or -2" for p2, and "not in the triangle" for the in-triangle boxes of p1 and p2. There is a full worked solution.
KEYWORDS: partial derivatives; stationary points in two variables; restricting a function to a line; derivative of a one-variable function; testing membership of a triangle; absolute extrema on a closed bounded set, absolute maximum, absolute minimum, global extrema, triangle, boundary, critical points, partial derivatives, two-variable optimisation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
