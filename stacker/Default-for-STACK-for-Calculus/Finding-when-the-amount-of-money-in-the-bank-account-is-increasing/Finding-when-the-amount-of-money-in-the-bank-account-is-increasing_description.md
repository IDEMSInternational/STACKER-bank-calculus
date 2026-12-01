GOAL: The student finds the time intervals where an account balance c1 + c2*cos t - c3*sin t increases, from the sign of its derivative.
DESCRIPTION: The student is given P(t) = c1 + c2*cos(t) - c3*sin(t) and asked when the money increases during the first T years. Answers are exact or to 4 decimal places. Two algebraic boxes are labelled "for the interval [pi, 2pi]" and "for the interval [3pi, T]". Each takes an inequality such as t1 < t and t < t2.
STRUCTURE: Two boxes shown together, each with its own tree (`prt1`, `prt2`) with three nodes. Neither is marked from the other.
RANDOMIZATION: `time` (T) is an integer from 10 to 19. `c1` is 500 to 900 in steps of 100. `c2` is 100 to 500 in steps of 50. `c3` is 150 to 550 in steps of 50.
ANSWER TESTS: Box 1 is pi + atan(k) < t < 2pi + atan(k). Box 2 is 3pi + atan(k) < t < T. Here k is read as the cos(t) coefficient of Maxima's solution, which appears to be -c3/c2. Each is accepted in any equivalent form, or with the end points rounded to 4 decimal places.
FEEDBACK: Putting each box's interval in the other's box gets 0.7, with a note. The 4 dp form of the right interval gets full marks. The worked solution differentiates, sets P' = 0 to get tan t = k, lists the critical points, and gives the two intervals.
KEYWORDS: derivatives of sine and cosine; increasing functions and the sign of the derivative; solving tan t = k; periodicity; inequalities, increasing function, derivative, trigonometric model, bank account, critical points, intervals, tangent

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
