GOAL: Find to two decimal places a 0/0 limit of (sqrt(x+1) - a)/(x - (a^2-1)) by multiplying by the conjugate.
DESCRIPTION: The student is asked for the limit as x tends to a^2-1 of (sqrt(x+1) - a)/(x - (a^2-1)), to two decimal places, or NO if it does not exist; one algebraic box.
STRUCTURE: One part, one box, marked by `prt1`: an equivalence check, then a quiet decimal-places check that changes no score.
RANDOMIZATION: `aa` is an integer 2 to 6; the limit point is aa^2 - 1.
ANSWER TESTS: The key `ta_1` is meant to be 1/(2*aa) rounded to two places, compared by algebraic equivalence. But `ta` is computed as limit(fx, x, aa), the limit at x = aa rather than at aa^2 - 1, so the key is the value of the function at x = aa: for aa = 2 it is 0.27 instead of 0.25, for aa = 3 it is 0.2 instead of 0.17.
FEEDBACK: No message for a wrong answer; the second node scores 0 either way. The general feedback is a worked solution with the conjugate, ending with 1/(2*aa) and then "=" the wrong key.
KEYWORDS: limits, indeterminate forms, rationalising with the conjugate, square roots, rounding to decimal places, limit, conjugate, rationalise, square root, indeterminate form, zero over zero, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
