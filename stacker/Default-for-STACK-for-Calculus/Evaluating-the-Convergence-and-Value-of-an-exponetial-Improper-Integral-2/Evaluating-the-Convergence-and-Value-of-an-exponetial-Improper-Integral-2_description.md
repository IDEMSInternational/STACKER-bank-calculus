GOAL: The student computes an exponential integral with an infinite upper bound through a limit, and classifies it as convergent.
DESCRIPTION: The student evaluates the integral from lower_lm to infinity of num*e^(-x/den) dx in an algebraic box, then picks convergent, divergent, or "Divergent and convergent" from a dropdown. A note says how to type inf, minf and %e.
STRUCTURE: Two parts shown together, marked separately by `prt1` (value) and `prt2` (dropdown).
RANDOMIZATION: `num` is drawn from 2 to 6, `lower_lm` from 1 to 8, and `den` from 4 to 13. The order of the dropdown options is shuffled. It always converges.
ANSWER TESTS: The value is num*den*e^(-lower_lm/den), by AlgEquiv. The dropdown's right option is "Convergent".
FEEDBACK: A node is meant to catch F(a) - F(b), with 0 marks and a message. The worked solution replaces infinity with t, integrates, evaluates and takes the limit.
KEYWORDS: improper integrals; a parameter t in place of infinity; integrating exponentials; limits as t grows; convergence, improper integral, exponential, convergent, divergent, limit at infinity, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
