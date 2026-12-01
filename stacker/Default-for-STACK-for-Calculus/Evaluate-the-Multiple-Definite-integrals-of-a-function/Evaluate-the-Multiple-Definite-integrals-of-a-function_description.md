GOAL: The student evaluates three definite integrals of r^2 - x^2 over adjoining intervals and sees that A = B + C, including an integral whose limits run from the larger to the smaller.
DESCRIPTION: For f(x) = r^2 - x^2, the student evaluates three integrals: A over [l, r], B over [l, m], and C from m down to r, where l < r < m. A fourth box asks for B + C. All four boxes are numerical.
STRUCTURE: Four boxes on one page, each with its own tree (`prt1` to `prt4`). The B + C box is marked against the true value, not against the student's own B and C.
RANDOMIZATION: `root_1` (r) is an integer from 1 to 5. `limit_1` is an integer from 0 to r - 1, `limit_2` is r, and `limit_3` is an integer from r + 1 to r + 5.
ANSWER TESTS: Each box takes the exact value of its integral (`ta_1`, `ta_2`, `ta_3`, and `ta_4` = B + C), accepted in any algebraically equivalent form.
FEEDBACK: `prt1` to `prt3` are meant to catch three mistakes: differentiating instead of integrating, adding F(b) + F(a), and taking F(a) - F(b). In `prt4`, node 1 is meant to catch a right sum that disagrees with the student's own A, B and C, and node 2 is meant to catch B - C. None of these can fire (see the notes). The worked solution evaluates each integral from the antiderivative r^2 x - x^3/3 and then shows A = B + C.
KEYWORDS: definite integrals; antiderivatives of polynomials; additivity over intervals; reversed limits, definite integral, additivity, splitting the interval, reversed limits, quadratic, properties of integrals

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
