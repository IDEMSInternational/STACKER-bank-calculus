GOAL: The student computes the gradient of a two-variable function by finding both partial derivatives.
DESCRIPTION: The student is given f(x,y) = k*x^2*sec(a*x) - k*x^2/(b*y^3) and asked for its gradient as a pair (box, box): the derivative in x in the first algebraic box and the derivative in y in the second. The x-derivative needs the product and chain rules with the derivative of secant. Despite the title, no directional derivative is asked.
STRUCTURE: One part with two boxes shown together, each marked by its own tree (`prt1` for the x component, `prt2` for the y component), one mark each, independent of each other.
RANDOMIZATION: `power_x` (the coefficient k) is drawn from 1 to 5, `coef_x` (a) from 1 to 4 and `coef_y` (b) from 1 to 4. No condition on the draw.
ANSWER TESTS: Box 1: the partial derivative in x, 2k*x*sec(a*x) + a*k*x^2*sec(a*x)*tan(a*x) - 2k*x/(b*y^3), any equivalent form. Box 2: the partial derivative in y, 3k*x^2/(b*y^4), any equivalent form. Floats are forbidden.
FEEDBACK: Each tree gives 1 for the right component, otherwise 0. Each recognises the two components swapped (the y-derivative in the x box, or the reverse) and says the inputs seem interchanged, for 0. Penalty 0.1 per wrong try. A worked solution after the attempt shows both partial derivatives and the gradient.
KEYWORDS: partial derivatives; product rule; chain rule; derivative of secant; gradient vector, gradient, partial derivatives, secant, product rule, two variables, gradient vector

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
