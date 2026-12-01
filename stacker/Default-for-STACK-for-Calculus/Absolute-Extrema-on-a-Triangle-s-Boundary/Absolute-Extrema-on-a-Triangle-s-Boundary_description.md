GOAL: The student finds the absolute maximum and minimum of a two-variable cubic on a closed triangle, by checking the interior critical points, the critical points along each edge and the overall extremes.
DESCRIPTION: The student is given f(x,y) and the vertices A, B, C of a triangle, then led step by step, with about 35 boxes in all:
- Step 1: f_x and f_y (algebraic).
- Step 2: f_y = 0 splits into 2y = 0 (case 1) or c + d x = 0 (case 2). For each case the student gives the two critical points p1 to p4, each as a column matrix, then f at each point (algebraic) and whether the point is in the triangle (true/false).
- Step 3 and after: for each edge, the derivative of f restricted to that edge (g'(x), h'(x), k'(x)), the edge points p5 to p10 as matrices with true/false "on the triangle" boxes, and f at those points.
- Finally: the global maximum and minimum values.
The part of the question text shown here was shortened, so the exact layout of the later steps was not all visible.
STRUCTURE: Many boxes are shown together, each marked by its own one-node tree (`prt1`, `prt2`, `prt3a` … `prt22`, `prtf14`, `prtf15`). Every box is compared with its own precomputed key, never with the student's earlier answers, so an early error is not followed through.
RANDOMIZATION: `params` is one of 54 preset sets of four coefficients and three triangle vertices (rational coordinates). The keys, including which points lie in the triangle, are computed from the chosen set.
ANSWER TESTS: Every box uses AlgEquiv against its key: any equivalent expression or matrix, and the right true/false value. The rows read p1 and p2 as matrix([±sqrt(-b/3*a)],[0]) and p3, p4 as matrix([-c/d],[±sqrt((3*a*c^2/d^2+b)/(-d))]). The maximum and minimum are lmax and lmin over the candidate values.
FEEDBACK: Each box scores 1 or 0. Some boxes have a fixed hint when wrong:
- f_x and f_y: differentiate with respect to x (or y).
- p1: set f_x = 0 and solve.
- f(p1), f(p2): substitute the point into f.
- p2: check that x is negative, with the note "sqrt(4)=+2 or -2".
- The in-triangle boxes for p1 and p2: say the point is not in the triangle.
The other boxes have no feedback. The worked solution shown afterwards fills in every value and includes a sketch of the region.
KEYWORDS: partial derivatives; critical points of functions of two variables; restricting a function to a line segment; single-variable critical points; deciding whether a point lies in a triangle; absolute extrema on a closed bounded region, absolute extrema, global maximum, global minimum, triangle region, boundary, critical points, partial derivatives, multivariable optimisation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
