GOAL: The student evaluates the integral from minus infinity to 0 of (a + b x) e^(-k x) by parts and a limit, and decides whether it converges.
DESCRIPTION: The student evaluates the integral of (a + b x) e^(-k x) dx from -infinity to 0 in an algebraic box (inf or minf allowed), then picks "Convergent", "Divergent" or "Divergent and convergent" from a dropdown that has no "not answered" option.
STRUCTURE: Two parts on one page, each with its own tree (`prt1` for the value, `prt2` for the dropdown). The two are marked separately.
RANDOMIZATION: `const1` (a) is an integer from -2 to 4, `coef_x` (b) from -4 to 2 and `coef_power` (k) from -5 to 4. It converges when k is negative, i.e. the exponential decays at minus infinity, and diverges when k is 0 or positive. The dropdown options are shuffled.
ANSWER TESTS: Value: the limit as t tends to minus infinity of the integral from t to 0, accepted in any equivalent form. Dropdown: the option matching the value (Divergent if it is inf or minf).
FEEDBACK: Two mistakes get 0.25 marks each, each with its own message: giving the antiderivative without applying the limits, and the value with the limits interchanged. The worked solution replaces minus infinity by t, integrates by parts, and takes the limit.
KEYWORDS: improper integrals over an infinite interval; replacing the infinite bound by t and taking a limit; integration by parts; limits of exponentials as x tends to minus infinity; convergence and divergence, improper integral, infinite limit, minus infinity, exponential, integration by parts, convergence, divergence

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
