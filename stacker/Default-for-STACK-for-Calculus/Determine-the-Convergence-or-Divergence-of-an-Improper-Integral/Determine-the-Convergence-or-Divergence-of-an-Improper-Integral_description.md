GOAL: The student evaluates an integral from 0 of a constant over a power of x as a limit from the right, and decides whether it converges.
DESCRIPTION: The student is shown the integral from 0 to U of N/(x^n sqrt(x)) dx, told that infinity is typed inf and minus infinity minf, types its value into an algebraic box, then picks "Convergent", "Divergent" or "Divergent and Convergent" from a dropdown.
STRUCTURE: Two parts shown together, `prt1` for the value and `prt2` for the verdict, each marked against the teacher's answer.
RANDOMIZATION: The upper limit `upper_limit` is an integer 3 to 12; `num` is the upper limit plus 2 to 4; `den1` is x, x^2 or x^3. The dropdown order is shuffled.
ANSWER TESTS: Value: the limit as t tends to 0 from the right, which is inf in every variant, by AlgEquiv. Verdict: the option matching it, "Divergent".
FEEDBACK: The value part recognises the antiderivative typed without limits (0.25) and the definite integral with the limits swapped (0.25), each with a message pointing to the worked solution. The verdict part has no messages. The worked solution rewrites the integral as a limit from the right, integrates the power, substitutes the limits and concludes.
KEYWORDS: improper integrals of the second kind, power rule for integration, one-sided limits, convergence and divergence, improper integral, convergence, divergence, one-sided limit, power of x, singularity at zero

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
