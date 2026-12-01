GOAL: The student evaluates the improper integral of x ln x from 0 to a whole number by parts, with a limit at 0, and says that it converges.
DESCRIPTION: The student calculates the integral of x log(x) from 0 to n, typing the exact value in an algebraic box. They then choose from a dropdown whether the integral is "Convergent", "Divergent" or "Divergent and convergent".
STRUCTURE: There are two parts, shown together, each with its own tree (`prt1`, `prt2`).
RANDOMIZATION: The upper limit `upper_lmt` is drawn from 1 to 5. The order of the dropdown options is shuffled. The integral always converges.
ANSWER TESTS: Part 1 expects (n^2/2) ln n - n^2/4, which is -1/4 when n = 1. Any equivalent form counts, and decimals are refused. Part 2 expects "Convergent".
FEEDBACK: There is no feedback beyond right or wrong. The worked solution integrates by parts with u = ln x and dv = x dx, evaluates from t to n, notes that t^2 ln t tends to 0, and concludes that the integral converges. The penalty is 0.1 a try.
KEYWORDS: improper integrals; integration by parts; natural logarithm; limits at 0; convergence, improper integral, integration by parts, natural log, convergent, x ln x, limit at zero

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
