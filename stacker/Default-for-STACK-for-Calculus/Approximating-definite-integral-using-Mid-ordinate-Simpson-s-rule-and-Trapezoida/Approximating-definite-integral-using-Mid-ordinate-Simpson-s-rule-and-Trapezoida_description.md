GOAL: The student approximates ∫ from −1 to 2 of sqrt(e^(−x) + k) dx by the midpoint, trapezoid and Simpson's rules, and finds each rule's error.
DESCRIPTION: The student is given n (4, 6 or 8) and the integral, and told to answer to 5 decimal places. There are six algebraic boxes (floats allowed): M_n and its error, T_n and its error, S_n and its error. The error is the exact value minus the approximation.
STRUCTURE: Six boxes shown together, each with its own tree, marked independently. The errors are compared with precomputed keys, not with the student's own approximations.
RANDOMIZATION: `const` (k) is a whole number from 1 to 5, and n is 4, 6 or 8.
ANSWER TESTS:
- The approximations are keyed to 5 dp and the errors to 4 dp.
- Each tree first checks an exact match. A second node then gives full marks for anything within an absolute 0.01, with "Well done, your answer is correct to ±0.01".
- Simpson's value is computed as (2·M_(n/2) + T_(n/2))/3.
FEEDBACK:
- For each of the three approximations, entering the exact integral (in its exact form) gets 0 and "You seem to have integrated directly".
- The worked solution has a sketch, the midpoints and endpoints, the formulas and each error. It writes Simpson's rule with Δx/2 instead of Δx/3 and "4f(x_n−1)", and its trapezoid and Simpson paragraphs both say "midpoint rule".
KEYWORDS: numerical integration; midpoint rule; trapezoidal rule; Simpson's rule; approximation error; decimal rounding, midpoint rule, mid-ordinate, trapezoidal rule, Simpson's rule, numerical integration, error, approximation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
