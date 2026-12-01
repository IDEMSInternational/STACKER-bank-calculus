GOAL: The student uses given chain-rule formulas to compute z_t and z_p when z depends on x and y, which depend on u and p, with u a function of t.
DESCRIPTION: The student is given z = aa y sin(bb x), x = cc u - p, y = p^bb u and u, a polynomial in t from expanding (dd - t^cc)(cc + t), with the formulas z_t = z_x x_u u_t + z_y y_u u_t and z_p = z_x x_p + z_y y_p. Two algebraic boxes: z_t and z_p.
STRUCTURE: Two parts shown together, marked separately.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd` are integers from -5 to 5, never 0.
ANSWER TESTS: z_t = `diff_1*diff_2*diff_3+diff_4*diff_5*diff_6` and z_p = `diff_1*diff_7+diff_4*diff_8`, by the Diff test (passes equivalent answers); the keys keep x, y, u, p and t as separate letters.
FEEDBACK: In each tree an answer of 0 (the derivative of z directly in t or p) scores 0 with a note to follow the formula. The worked solution writes out each factor and both results.
KEYWORDS: partial derivatives; multivariable chain rule through several levels of intermediate variables, chain rule, partial derivatives, z_t, z_p, guided, nested variables, multivariable

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
