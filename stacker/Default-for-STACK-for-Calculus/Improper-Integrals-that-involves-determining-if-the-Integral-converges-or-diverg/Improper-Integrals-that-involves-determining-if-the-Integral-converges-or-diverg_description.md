GOAL: Evaluate an improper integral of a linear function times a decaying exponential, using integration by parts, and say whether it converges.
DESCRIPTION: The student evaluates the integral from n to ∞ of (p + q x) e^(-k x) dx, typing the value in an algebraic box (∞ is entered as inf). They then choose "converges", "diverges" or "converges and diverges" from a drop-down.
STRUCTURE: Two parts shown together, each with its own tree; neither is marked from the other.
RANDOMIZATION: `const_1` is an integer from 1 to 5, `const_2` from 0 to 8, the lower limit `l_1` from 0 to 4, and `coef` from 2 to 6. The menu order is shuffled. The integral always converges.
ANSWER TESTS: Value: the expanded limit, e^(-k n)((p + q n)/k + q/k^2) in some form, by AlgEquiv. Menu: "converges".
FEEDBACK: Value: a node meant to catch F(a) - F(b) gets 0 with a message. Menu: right or wrong only. The worked solution replaces ∞ by t, integrates by parts and takes the limit.
KEYWORDS: improper integrals as limits; integration by parts; limits of exponentials at infinity; convergence of integrals, improper integral, convergence, divergence, integration by parts, exponential decay, infinite limit

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
