GOAL: The student builds dz/dx, where z depends on x and on y = sin(x^cc), from the partials z_x and z_y and the derivative dy/dx.
DESCRIPTION: The student is given z = dd x^aa + ee y^bb and y = sin(x^cc) and the formula dz/dx = z_x + z_y dy/dx. Four algebraic boxes in order: z_x, z_y, dy/dx, then dz/dx.
STRUCTURE: Four boxes shown together, each marked on its own; the last is not marked from the first three.
RANDOMIZATION: `aa`, `bb`, `cc` are integers from 1 to 5; `dd`, `ee` are integers from -5 to 5, never 0.
ANSWER TESTS: z_x = dd aa x^(aa-1), z_y = ee bb y^(bb-1), dy/dx = cc x^(cc-1) cos(x^cc), each any equivalent form; dz/dx = `func1+func2a*func2b` by the Diff test (passes equivalent answers), with y kept as a letter.
FEEDBACK: The three steps have no feedback beyond right or wrong. For dz/dx, giving z_x alone scores 0.3 with a note that y was ignored and a hint that the formula was given. The worked solution lists each piece and the result.
KEYWORDS: partial derivatives; chain rule for a function of two variables with one dependent on the other; derivative of sine of a power, chain rule, total derivative, dz/dx, partial derivative, implicit dependence, guided steps, multivariable

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
