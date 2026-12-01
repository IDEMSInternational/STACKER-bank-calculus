GOAL: The student finds the limit of sin(kx)/x at 0, where it tends to k, or at 1, by substitution.
DESCRIPTION: The student evaluates the limit of sin(var_1*x)/x as x tends to 0 or 1, and types the value into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `var_1` is drawn from 1 to 10. The limit point `var_limit` is 0 or 1.
ANSWER TESTS: The answer is `ta`, Maxima's limit: var_1 at 0, sin(var_1) at 1. AlgEquiv, so an exact form is needed (a decimal of sin(var_1) is not equivalent).
FEEDBACK: Right or wrong only. At 0, the worked solution uses the small-angle approximation and a table of values near 0. At 1, it substitutes directly and shows the same table.
KEYWORDS: limits; small-angle behaviour of sine; the limit of sin(kx)/x at 0; direct substitution; tables of values, limit, sine, sin(kx)/x, small angle, table of values, substitution

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
