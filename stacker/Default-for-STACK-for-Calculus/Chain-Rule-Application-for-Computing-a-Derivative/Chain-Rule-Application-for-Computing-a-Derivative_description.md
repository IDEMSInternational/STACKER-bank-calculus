GOAL: The student finds dw/dt when w depends on x, y and z, each a function of t, using the multivariable chain rule.
DESCRIPTION: The student is given w = (aa x - z)(x + bb z)/y^cc expanded, x = t^dd + cc, y = cos(bb t), z = dd t, and asked for dw/dt in one algebraic box. The formula is not given in the question.
STRUCTURE: One part.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd` are integers from -5 to 5, never 0.
ANSWER TESTS: dw/dt = ratsimp of w_x x' + w_y y' + w_z z' (`ta`), by the Diff test (passes equivalent answers); the key keeps x, y, z and t as separate letters.
FEEDBACK: The derivative of w directly in t (`mistake1`) scores 0.3 with a note that x, y and z were left out and the formula as a hint. The sum of the t-derivatives of w, x, y and z (`mistake2`) scores 0 with feedback explaining the chain rule for z = f(x, y). The worked solution writes the formula, the products and the simplified result.
KEYWORDS: partial derivatives; multivariable chain rule; quotient and power rules; derivative of cosine, chain rule, dw/dt, partial derivatives, three intermediate variables, total derivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
