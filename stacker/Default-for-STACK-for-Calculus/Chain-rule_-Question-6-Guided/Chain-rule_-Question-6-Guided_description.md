GOAL: The student applies supplied chain-rule expansions to find the partials of w in t and in s, where w depends on x, y, z and these depend on p, t and s.
DESCRIPTION: The student is given w = sqrt(x^aa + y^aa) + bb z/y, x = sin(cc p), y = bb p + dd t - ee s, z = t^dd/s^aa and p = bb - aa t, with the formulas w_t = w_x x_p p' + w_y y_p p' + w_y y_t + w_z z_t and w_s = w_y y_s + w_z z_s. Two algebraic boxes: w_t and w_s.
STRUCTURE: Two parts shown together, marked separately.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd`, `ee` are integers from -5 to 5, never 0.
ANSWER TESTS: w_t = `ta1` and w_s = `ta2`, by the Diff test (passes equivalent answers), with x, y, z, p, t, s kept as separate letters.
FEEDBACK: Each tree checks the derivative of w directly in t or s (which is 0), with score 0 and no feedback text. The worked solution lists the partials and the two formulas.
KEYWORDS: partial derivatives; multivariable chain rule with several intermediate variables; derivatives of roots, quotients and sine, chain rule, partial derivatives, dw/dt, dw/ds, guided, intermediate variables, multivariable

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
