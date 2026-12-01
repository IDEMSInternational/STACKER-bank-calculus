GOAL: The student finds dz/dx when z depends on x and on y, with y = sin(x^cc), using the chain rule formula given.
DESCRIPTION: The student is given z = dd x^aa + ee y^bb and y = sin(x^cc), and reminded that dz/dx = z_x + z_y dy/dx. One algebraic box for dz/dx.
STRUCTURE: One part.
RANDOMIZATION: `aa`, `bb`, `cc` are integers from 1 to 5; `dd`, `ee` are integers from -5 to 5, never 0.
ANSWER TESTS: dz/dx = `func1+func2a*func2b`, that is dd aa x^(aa-1) + ee bb y^(bb-1) cc x^(cc-1) cos(x^cc), by the Diff test (passes equivalent answers). The key leaves y as a letter.
FEEDBACK: An answer equal to the partial z_x alone scores 0.3 with a note that y = sin(x^cc) was ignored and a hint that the formula was given. The worked solution substitutes into the formula and simplifies.
KEYWORDS: partial derivatives; chain rule; total derivative; derivative of sine, chain rule, total derivative, partial derivative, dz/dx, composite function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
