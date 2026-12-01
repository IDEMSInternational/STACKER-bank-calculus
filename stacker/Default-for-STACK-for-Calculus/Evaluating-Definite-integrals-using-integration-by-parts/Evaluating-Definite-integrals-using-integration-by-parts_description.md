GOAL: The student evaluates a definite integral of a linear factor times an exponential by integration by parts.
DESCRIPTION: The student evaluates the integral of (p + q x) e^(a x/(a+2)) dx between two small integers, in one algebraic box for the exact value. Decimals are allowed.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `aa` is an integer from 1 to 4, `bb` = `aa` + 2 and `cc` is an integer from 0 to 3. The linear factor is either `bb`·`cc` + `aa` x or `aa` + `bb` x. `lower_limit` is an integer from 0 to 3 and `upper_limit` is 1 to 3 above it.
ANSWER TESTS: The exact value (ratsimp of the definite integral), accepted in any algebraically equivalent form. A decimal approximation does not match.
FEEDBACK: Mistakes that each get 0.5 marks: an antiderivative plus a constant, given instead of a value; the value with the limits interchanged; and the right value with + c added. Each has its own message. A third node, meant for an antiderivative without the constant, tests the same expression as the first and so never fires. The worked solution picks u and dv, computes du and v, and applies the formula with limits.
KEYWORDS: integration by parts; choosing u and dv; integral of e^(kx); evaluating between limits; exact arithmetic with powers of e, definite integral, integration by parts, exponential, linear times exponential, exact answer

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
