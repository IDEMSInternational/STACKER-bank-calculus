GOAL: The student evaluates an integral of n/sqrt(b(U - x)), unbounded at its upper limit U, and decides whether it converges.
DESCRIPTION: The student evaluates the integral of n/sqrt(bU - bx) dx from L to U and enters the value in an algebraic box (inf, minf and sqrt(a) allowed). The student then picks "Convergent", "Divergent" or "Divergent and convergent" from a dropdown.
STRUCTURE: Two parts on one page, each with its own tree (`prt1` for the value, `prt2` for the dropdown). The two are marked separately.
RANDOMIZATION: `num` is an integer from 1 to 3, `lower_lm` from 0 to 5 and `b` from 2 to 7. `upper_lm` is `lower_lm` plus 2 to 6. The dropdown options are shuffled.
ANSWER TESTS: Value: Maxima's improper integral, an exact surd such as 2 sqrt(6)/3, accepted in any algebraically equivalent form. Dropdown: the option matching it (always Convergent here).
FEEDBACK: Node 1 is meant to catch F(a) - F(b), the reversed limits, for 0 marks and a hint, but it cannot match (see the notes). The worked solution explains why the integral is improper, replaces U by t, substitutes u = b(U - x) with the new limits, integrates and takes the limit.
KEYWORDS: improper integrals with an endpoint discontinuity; one-sided limits; substitution u = linear expression; integral of u^(-1/2); convergence and divergence, improper integral, discontinuity, square root, endpoint singularity, convergence, divergence, substitution

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
