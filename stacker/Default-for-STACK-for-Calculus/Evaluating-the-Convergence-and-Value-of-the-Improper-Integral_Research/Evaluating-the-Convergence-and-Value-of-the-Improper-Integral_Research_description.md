GOAL: The student evaluates the improper integral of a constant over a power of (x+k) out to infinity and decides whether it converges.
DESCRIPTION: The student evaluates the integral from lower_lm to infinity of num/(x+denom_const)^power dx in an algebraic box (inf if it diverges), then picks convergent, divergent, or "Divergent and convergent" from a dropdown. A note says how to type inf and minf.
STRUCTURE: Two parts shown together, marked separately by `prt1` (value) and `prt2` (dropdown).
RANDOMIZATION: `num` is drawn from 1 to 10, `denom_const` from 4 to 7, and `lower_lm` from 1 to 5. `power` is 0 to 4 plus 2/k, with k from 2 to 5. It is 1 or less (divergent) when the whole-number part is 0, about one draw in five, and above 1 (convergent) otherwise. The order of the dropdown options is shuffled.
ANSWER TESTS: The value is Maxima's limit of the integral up to t: num*(lower_lm+denom_const)^(1-power)/(power-1) when it converges, inf when it diverges. AlgEquiv. The dropdown's right option is "Convergent" or "Divergent" to match.
FEEDBACK: A node is meant to catch F(a) - F(b), with 0 marks and a message. The worked solution replaces infinity with t, integrates, evaluates from lower_lm to t, takes the limit, and states the verdict.
KEYWORDS: improper integrals; power rule for integration; limits at infinity; p-integral behaviour; convergence and divergence, improper integral, convergence, divergence, power function, p-integral, infinite limit, rational function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
