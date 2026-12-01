GOAL: The student builds the 2x2 matrix of partial derivatives of a transformation (u, v) to (x, y) and takes its determinant to get the Jacobian.
DESCRIPTION: The student is given x = var1 u + var2 v^var3 and y = var3 u^var4 - var2 v and the Jacobian formula. A 2x2 matrix box takes the matrix of partials, then an algebraic box takes its determinant.
STRUCTURE: Two parts shown together and marked separately; the determinant tree also checks the student's own matrix.
RANDOMIZATION: `var1`, `var2` are integers from -3 to 3, never 0; `var3`, `var4` from 1 to 3.
ANSWER TESTS: The matrix [[x_u, x_v], [y_u, y_v]], each entry any equivalent form; the determinant x_u y_v - x_v y_u, any equivalent form.
FEEDBACK: For the determinant: adding the two diagonal products, subtracting them in the wrong order, and the correct determinant of a wrong matrix entered in the first box each score 0 with their own message. The worked solution shows the matrix and its determinant.
KEYWORDS: partial derivatives; Jacobian matrix; 2x2 determinant; change of variables, Jacobian, determinant, partial derivatives, transformation, change of variables, matrix, u v

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
