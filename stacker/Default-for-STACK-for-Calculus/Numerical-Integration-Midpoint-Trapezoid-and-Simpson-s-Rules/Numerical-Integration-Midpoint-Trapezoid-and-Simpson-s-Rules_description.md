GOAL: The student approximates a definite integral with the midpoint, trapezoid and Simpson's rules for a given n, and finds each rule's error against the exact value.
DESCRIPTION: The student uses n subintervals to approximate the integral of f(x) from a to b, where f is 1/(x^3+1) or 3/(x^4-5). The text asks for both 2 and 4 decimal places. There are six algebraic boxes: M_n and its error, T_n and its error, S_n and its error. Decimals are allowed.
STRUCTURE: There are six parts, shown together, each with its own tree (`prt1` to `prt6`). Each is marked on its own.
RANDOMIZATION: `a` is 1 or 2, `b` is 7 or 8, and `n` is 4, 6 or 8. The integrand is drawn by `rand` inside the function definition `f(x)`.
ANSWER TESTS: Each box first takes the 4-decimal-place value by algebraic equivalence. Each error is the exact integral minus the rule's value, rounded to 4 decimal places. Within 0.01, M_n scores 1, but T_n, S_n and the three errors score 0.
FEEDBACK: The approximations have a node meant to catch "integrated exactly instead of using the rule", worth 0 with a message. The worked solution shows a JSXGraph sketch of f, the midpoints and endpoints, each rule's formula and result, and each error. The penalty is 0.1 a try.
KEYWORDS: numerical integration; midpoint rule; trapezoidal rule; Simpson's rule; approximation error, numerical integration, midpoint rule, trapezoid rule, Simpson's rule, approximation error, definite integral, Riemann sum

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
