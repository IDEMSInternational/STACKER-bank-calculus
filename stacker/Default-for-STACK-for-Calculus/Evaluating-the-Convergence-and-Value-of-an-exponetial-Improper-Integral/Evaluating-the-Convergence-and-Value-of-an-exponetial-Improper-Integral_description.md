GOAL: The student evaluates the improper integral of a decaying exponential out to infinity and says whether it converges.
DESCRIPTION: The student evaluates the integral from lower_lm to infinity of num*e^(-x/den) dx, typing the value into an algebraic box, then picks from a dropdown that the integral is convergent, divergent, or "Divergent and convergent". A note says how to type inf, minf and %e.
STRUCTURE: Two parts shown together: `prt1` marks the value, `prt2` the dropdown. They are marked separately.
RANDOMIZATION: `num` is drawn from 2 to 6, `lower_lm` from 1 to 8, and `den` from 4 to 13. The order of the dropdown options is shuffled. The integral always converges.
ANSWER TESTS: The value is num*den*e^(-lower_lm/den), by AlgEquiv. The dropdown's right option is "Convergent".
FEEDBACK: A node is meant to catch the antiderivative taken in the wrong order, F(a) - F(b), with 0 marks and a message. The worked solution replaces infinity with b, integrates, evaluates from lower_lm to b, and takes the limit.
KEYWORDS: improper integrals; replacing an infinite bound by a variable and taking a limit; antiderivative of an exponential; limits at infinity; convergence, improper integral, exponential decay, convergence, divergence, infinite limit, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
