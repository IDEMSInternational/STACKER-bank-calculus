GOAL: The student computes both partial derivatives of a*x^n*e^(cy) and assembles them into the total differential dz.
DESCRIPTION: The student is given z = a*x^n*e^(cy). Step 1: they enter f_x and f_y in two algebraic boxes. Step 2: they enter dz in terms of dx and dy in a third box.
STRUCTURE: Three boxes shown together, each with its own tree (`prt1`, `prt2`, `prt3`). Step 2 is not marked from step 1.
RANDOMIZATION: `aa` is a nonzero integer from -7 to 7, `bb` an integer from 2 to 5, and `cc` an integer from 2 to 6.
ANSWER TESTS: f_x = a*n*x^(n-1)*e^(cy) and f_y = a*c*x^n*e^(cy), each in any equivalent form. dz = f_x*dx + f_y*dy, in any equivalent form, with dx and dy as plain variables.
FEEDBACK: The trees mean to catch two mistakes: giving f_y for f_x (and the reverse), and subtracting the dy term in dz. All score 0. The worked solution recalls the definition of the total differential, computes both partial derivatives, and writes dz.
KEYWORDS: partial derivatives; power and exponential rules; total differential of a two-variable function, total differential, partial derivatives, dz, two variables, exponential, multivariable calculus

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
