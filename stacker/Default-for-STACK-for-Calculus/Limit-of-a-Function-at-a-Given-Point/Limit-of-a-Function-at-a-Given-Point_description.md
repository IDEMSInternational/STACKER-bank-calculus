GOAL: Evaluate the limit at x = a of a quotient whose expanded numerator contains the factor x-a, by factorising and cancelling.
DESCRIPTION: The student is asked for the limit as x tends to aa of expand((cc*x-bb)(x-aa))/(x-aa), for example (2x^2-x-3)/(x+1) as x tends to -1, or NO if it does not exist; one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` is 1 to 6 with a random sign; `cc` is 2 or 3; `bb` is 1 to 7 with a random sign, excluding multiples of cc, so cc*x - bb never shares a factor and the answer is never 0.
ANSWER TESTS: The right answer is cc*aa - bb; algebraic equivalence, decimals refused.
FEEDBACK: A wrong answer scores 0 and is shown the factorisation (cc*x-bb)(x-aa)/(x-aa) = cc*x-bb, to be evaluated at aa. No general worked solution. Penalty 0.1.
KEYWORDS: limits; factorising quadratics; removable discontinuity; indeterminate form 0/0, limit, factorise, cancel common factor, removable discontinuity, indeterminate form, rational function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
