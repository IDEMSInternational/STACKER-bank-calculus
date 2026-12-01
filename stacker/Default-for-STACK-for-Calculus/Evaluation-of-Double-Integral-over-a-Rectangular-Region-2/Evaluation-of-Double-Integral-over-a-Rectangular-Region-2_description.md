GOAL: The student computes a double integral of y·e^(y²−kx) over a rectangle by integrating in y and then in x.
DESCRIPTION: The student computes ∬_R y e^(y²−kx) dA over R = [a,b] × [c,d], where d is a square root. The answer goes in one algebraic box. The text says nothing about rounding.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `lower_x` is drawn from 0..3 and `upper_x` is `lower_x` plus 1..3. `lower_y` is drawn from 0..2 and `upper_y` = sqrt(0..8 + lower_y). `coeff_x` (k) is drawn from 2..5. Nothing keeps `upper_y` above `lower_y`.
ANSWER TESTS: The key `ta1` is the value rounded to 2 decimal places, and it is compared with AlgEquiv. Only that 2-decimal number is accepted; the exact value is not.
FEEDBACK: Integrating in y both times or in x both times gets 0 with a hint to rewrite the integral as an iterated one. The worked solution does the y integral by substitution and then the x integral. However, it writes the final 2-decimal answer where the inner integral should be, and it integrates that number in x.
KEYWORDS: double integrals; iterated integration; u-substitution; exponential integrals; decimal rounding, double integral, rectangular region, iterated integral, substitution, exponential, decimal answer

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
