GOAL: The student finds dy/dx implicitly for a y^b + c x^d = e x^g by differentiating both sides with respect to x and solving for dy/dx.
DESCRIPTION: The student differentiates both sides of the equation with respect to x, typing the left side's derivative and the right side's derivative in two algebraic boxes. The left side contains dy/dx, typed literally. They then give dy/dx in a third box.
STRUCTURE: There are two steps, shown together. `prt1` marks the two sides as a set, so the sides may be swapped. `prt2` marks dy/dx on its own.
RANDOMIZATION: `aa` and `cc` are drawn from -7 to 7 with 0 left out, `ee` from -5 to 5 with 0 left out, the powers `bb` and `gg` from 1 to 5, and `dd` from 1 to 9.
ANSWER TESTS: Step 1 expects a b y^(b-1) dy/dx + c d x^(d-1) on the left and e g x^(g-1) on the right. Step 2 expects (e g x^(g-1) - c d x^(d-1))/(a b y^(b-1)). All use algebraic equivalence.
FEEDBACK: The intended named mistakes are treating y as a constant, differentiating the right side in y, and adding a constant of integration to dy/dx, each worth 0 with a message. The worked solution differentiates term by term with the chain rule and isolates dy/dx. Its table of rules gives the derivative of √f as f'/(2f). The penalty is 0.1 a try.
KEYWORDS: implicit differentiation; chain rule; power rule, implicit differentiation, dy/dx, chain rule, implicit function, power rule, derivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
