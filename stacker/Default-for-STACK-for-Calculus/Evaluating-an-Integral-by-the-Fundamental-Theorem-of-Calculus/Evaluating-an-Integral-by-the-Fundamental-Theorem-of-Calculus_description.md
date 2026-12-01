GOAL: The student uses the fundamental theorem of calculus to evaluate a definite integral of a polynomial in t over an interval that crosses zero.
DESCRIPTION: The student evaluates the integral from lower_limit to upper_limit of coef_t*t^power - constant dt and types the number into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `lower_limit` is -4 or -3, `upper_limit` 4 or 5, `power` 2 to 5, `constant` 4 to 11, and `coef_t` 6 to 8.
ANSWER TESTS: The answer is `ta1`, the integral's value converted to a float. AlgEquiv (quiet), and floats are allowed.
FEEDBACK: Right or wrong only. The worked solution recalls the power rule, writes the antiderivative in brackets with the bounds, and gives the value.
KEYWORDS: fundamental theorem of calculus; power rule antiderivatives; evaluating an antiderivative at both bounds; powers of negative numbers, fundamental theorem of calculus, definite integral, polynomial, antiderivative, evaluate at limits, numerical answer

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
