GOAL: The student evaluates an integral from 0 whose integrand is unbounded at 0, as a one-sided limit.
DESCRIPTION: The student is shown ∫ from 0 to u of num/(x·x·aa·sqrt(x)), a multiple of x^(-5/2), for example ∫_0^4 12/(5 x^(5/2)). There is one algebraic box for its value, and no dx is printed. Nothing tells the student how to enter infinity.
STRUCTURE: One part, one box, one single-node tree.
RANDOMIZATION: `num` is a whole number from 9 to 17, `aa` from 4 to 9 and `upper_lmt` from 3 to 5.
ANSWER TESTS: The key `ta1` is the limit, as ε → 0+, of the antiderivative evaluated from ε to u. It is infinite (`inf`) for every draw, tested with AlgEquiv.
FEEDBACK: 1 or 0, with no messages. The worked solution shows the antiderivative, the limit set-up with ε written as the symbol ∈, and the result.
KEYWORDS: improper integrals; antiderivatives of powers; one-sided limits; divergence, improper integral, unbounded integrand, singularity at zero, one-sided limit, divergence, finite interval

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
