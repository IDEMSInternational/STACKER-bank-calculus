GOAL: The student finds the tangent plane and parametric normal line at a point of a surface that links x^p*y^q with z*e^(x+y).
DESCRIPTION: The student is given the surface x^p*y^q = -a1*z*e^(x+y) - a2 and a point (c, -c, c3). They enter the tangent plane equation in one algebraic box, and the three coordinates of the normal line in t in three more boxes.
STRUCTURE: Four boxes shown together, each with its own tree (`prt1` to `prt4`). None is marked from another.
RANDOMIZATION: `a1` is an integer from -8 to -2. `a2` is an integer from -50 to 49. `power_x` and `power_y` are integers from 1 to 3. `c1` and `c3` are integers from 1 to 4, and `c2` = -`c1`. Nothing ties `a2` to the point.
ANSWER TESTS: The tangent plane is the expanded equation t1(x - c1) + t2(y - c2) + t3(z - c3) = 0, where t1, t2, t3 are the partial derivatives of x^p*y^q + a1*z*e^(x+y) + a2 at the point. It is accepted in any equivalent form. The normal line coordinates are c1 + t1*t, c2 + t2*t and c3 + t3*t, each in any equivalent form.
FEEDBACK: For the plane, evaluating the gradient with x and y swapped gets 0 and a note. For each line coordinate, giving another coordinate's expression gets 0 and a note. The worked solution rewrites the surface as F = 0, computes and evaluates the gradient, writes the plane, and writes the line.
KEYWORDS: partial derivatives; product and exponential rules; gradient vector; tangent plane equation; parametric normal line, tangent plane, normal line, gradient, implicit surface, partial derivatives, exponential, multivariable calculus

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
