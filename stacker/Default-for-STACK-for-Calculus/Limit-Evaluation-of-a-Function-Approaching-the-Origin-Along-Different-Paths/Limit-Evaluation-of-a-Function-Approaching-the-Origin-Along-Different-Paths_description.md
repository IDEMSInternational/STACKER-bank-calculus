GOAL: Show that a two-variable limit at the origin does not exist by comparing its values along the two axes and along y = x.
DESCRIPTION: The student evaluates the limit at (0,0) of x^n y^n/(x^(2n) + b y^(2n)) along the x-axis, along the y-axis and along y = x (three algebraic boxes, each a number), then chooses from a dropdown whether the limit "Exists" or "Doesn't exist".
STRUCTURE: Four boxes shown together, each with its own tree (`prt1` to `prt4`), not marked from each other.
RANDOMIZATION: `aa` (the power n) is 1 or 2; `bb` is an integer 1 to 5. The dropdown order is fixed.
ANSWER TESTS: Along each axis the limit is 0; along y = x it is 1/(1+bb); algebraic equivalence. The dropdown key is the option marked true, which is "Exists".
FEEDBACK: The x-axis box's wrong-answer message speaks of `var_x`, `var_y` and a factorisation (cc*x+y)(aa*x-bb*y)/... from another question. The other boxes give no message. The general feedback works the three paths and concludes that the limit cannot exist. Penalty 0.1.
KEYWORDS: limits of functions of two variables, limits along paths, rational functions, existence of limits, multivariable limit, two variables, path, origin, limit does not exist, along axes, y equals x

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
