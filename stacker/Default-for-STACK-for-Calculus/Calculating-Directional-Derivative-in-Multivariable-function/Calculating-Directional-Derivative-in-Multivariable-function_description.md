GOAL: The student finds the directional derivative of f(x,y,z) = x^2 y^3 − k x z along a given vector, through its partial derivatives and the unit vector.
DESCRIPTION: The student is asked to determine D_u f for f along u = (p, q, r), for example (−3, 4, 2). There are six algebraic boxes:
- the partial derivatives f_x, f_y and f_z (labelled "∇f_x" and so on);
- the length of u;
- the unit vector, as a list [?, ?, ?];
- D_u f, an expression in x, y and z (no point is given).
STRUCTURE: Six boxes shown together, each with its own two-node tree. They are not linked: the later boxes are compared with keys, not with the student's earlier answers.
RANDOMIZATION: `point_x` is −5 to −2, `point_y` is 2 to 6, `point_z` is 0 to 4 and `coef1` (k) is 0 to 4.
ANSWER TESTS: AlgEquiv against each key. That is any equivalent form of the partial derivatives, of sqrt(p^2 + q^2 + r^2), of the list of components divided by the norm, and of ∇f·u/|u|.
FEEDBACK:
- For f_x, the antiderivative in x gets 0 and "find the differentiation not integration".
- The f_y and f_z nodes and the nodes for the norm, the unit vector and D_u f are built from `quiz_expr`, `gradient1`, `gradient2` and `gradient3`, none of which is defined. Their messages (about substituting the wrong coordinate) are partly garbled.
- The worked solution shows each step.
KEYWORDS: partial derivatives; gradient; magnitude of a vector; unit vectors; dot product; directional derivative, directional derivative, gradient, partial derivatives, unit vector, norm, multivariable calculus

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
