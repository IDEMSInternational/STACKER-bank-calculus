GOAL: The student uses given chain-rule formulas to find z_t and z_p, where z depends on x and y, these depend on u and p, and u depends on t.
DESCRIPTION: The student is given z = aa y sin(bb x), x = cc u - p, y = p^bb u and u, a polynomial in t from expanding (dd - t^cc)(cc + t), together with the formulas z_t = z_x x_u u_t + z_y y_u u_t and z_p = z_x x_p + z_y y_p. Two algebraic boxes: z_t and z_p.
STRUCTURE: Two parts shown together, marked separately.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd` are integers from -5 to 5, never 0 (so u can contain negative powers of t).
ANSWER TESTS: z_t = `diff_1*diff_2*diff_3+diff_4*diff_5*diff_6` and z_p = `diff_1*diff_7+diff_4*diff_8`, each compared by the Diff test, which passes algebraically equivalent answers. The keys keep x, y, u, p and t as separate letters, so the answer appears to be expected in those mixed variables.
FEEDBACK: In each tree an answer of 0 (the derivative of z directly in t or in p, `mistake1` and `mistake22`) scores 0 with a note to follow the formula in the question. The worked solution writes out each factor of both formulas and the two results.
KEYWORDS: partial derivatives; multivariable chain rule; product and power rules; derivative of sine, chain rule, partial derivatives, multivariable, z_t, z_p, composite functions

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
