GOAL: The student computes dw/dt for w depending on x, y and z, each a function of t, by combining partial derivatives with the rates of x, y and z.
DESCRIPTION: The student is given w = (aa x - z)(x + bb z)/y^cc expanded, x = t^dd + cc, y = cos(bb t), z = dd t, and asked for dw/dt in one algebraic box, with no formula given.
STRUCTURE: One part.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd` are integers from -5 to 5, never 0.
ANSWER TESTS: dw/dt = ratsimp of w_x x' + w_y y' + w_z z' (`ta`), by the Diff test (passes equivalent answers); the key keeps x, y, z and t as separate letters.
FEEDBACK: The derivative of w directly in t (`mistake1`) scores 0.3 with the formula as a hint. The sum of the t-derivatives of all four functions (`mistake2`) scores 0 with an explanation of the chain rule. The worked solution writes the formula, the products and the simplified result.
KEYWORDS: partial derivatives; multivariable chain rule; differentiation of powers and trigonometric functions, chain rule, total derivative, multivariable calculus, partial derivatives, dw/dt, three intermediate variables

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
