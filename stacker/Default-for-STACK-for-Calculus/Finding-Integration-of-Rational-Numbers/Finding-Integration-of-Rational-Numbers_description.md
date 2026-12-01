GOAL: The student evaluates the definite integral of k/x between two positive whole-number limits, to 3 decimal places.
DESCRIPTION: The student evaluates ∫ k/x dx from l to u, for example the integral of 7/x from 3 to 9, and writes the value to 3 decimal places in one algebraic box.
STRUCTURE: One part, one box, one tree `prt1` with four nodes: a check of the right answer, then three mistake checks.
RANDOMIZATION: `numer` (k) is from 1 to 9 and the lower limit `l_limit` from 1 to 10. The upper limit `u_limit` is the lower limit plus 2 to 11.
ANSWER TESTS: `ans1` is compared by algebraic equivalence with `ta`, the value k(ln u - ln l) rounded to 3 decimal places. Only that rounded number matches: an exact answer such as 7*log(3), or more decimals, gets 0.
FEEDBACK: A right answer gets 1. The mistake nodes all score 0 with a message. The answers inf and infinity are taken as the power rule wrongly applied to x^(-1), and the message reminds the student that the rule needs r ≠ -1. The answer -k/x^2 is taken as differentiating instead of integrating. Each wrong try costs a penalty of 0.1. The worked solution gives the general result for a/x between b and c, then k ln x between the limits and the rounded value.
KEYWORDS: definite integrals, antiderivative of 1/x as natural log, log rules, rounding to decimal places, definite integral, 1/x, natural logarithm, ln, rational function, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
