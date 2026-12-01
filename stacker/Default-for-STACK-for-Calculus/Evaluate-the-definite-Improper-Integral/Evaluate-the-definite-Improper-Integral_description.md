GOAL: The student evaluates an integral of num/(d + k z) whose lower limit is the point where the denominator is zero, and decides whether it converges.
DESCRIPTION: The student evaluates the integral of n/(d + k z) dz from z = -d/k, where the integrand is unbounded, up to an integer. The student enters the value in an algebraic box (inf or minf allowed), then picks "Convergent", "Divergent" or "Divergent and convergent" from a dropdown.
STRUCTURE: Two parts on one page, each with its own tree (`prt1` for the value, `prt2` for the dropdown). The two are marked separately.
RANDOMIZATION: `num` is an integer from 1 to 3, `den_const` (d) from 2 to 11, `coeff_z` (k) from 1 to 5 and `upper_limit` from -1 to 3. `lower_limit` is an integer from -7 to -3, but it is not the limit shown. The dropdown options are shuffled.
ANSWER TESTS: Value: the limit as t tends to -d/k from above of F(upper) - F(t), accepted in any equivalent form. Dropdown: the option matching that value (Divergent if it is inf or minf).
FEEDBACK: No mistakes are recognised; each part gives 1 mark or 0. The worked solution replaces the singular end by t, substitutes u = d + k z, integrates to a logarithm and takes the limit, using ln X tending to minus infinity as X tends to 0 from above.
KEYWORDS: improper integrals with an infinite discontinuity; one-sided limits; substitution u = linear expression; integral of 1/u as a logarithm; ln X tending to minus infinity as X goes to 0+; convergence and divergence, improper integral, discontinuity, vertical asymptote, logarithm, reciprocal, convergence, divergence, one-sided limit, inf

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
