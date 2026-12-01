GOAL: The student evaluates a double integral of y·e^(y²−kx) over a rectangle as an iterated integral, using a substitution for the y integral.
DESCRIPTION: The student computes ∬_R y e^(y²−kx) dA over R = [a,b] × [c,d], where d is a square root. The answer goes in one algebraic box, exact or correct to 2 decimal places.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `lower_x` is drawn from 0..3 and `upper_x` is `lower_x` plus 1..3. `lower_y` is drawn from 0..2 and `upper_y` = sqrt(lower_y² + 1..9). `coeff_x` (k) is drawn from 2..5.
ANSWER TESTS: The exact value ½(e^(d²) − e^(c²))(e^(−ka) − e^(−kb))/k scores 1 (AlgEquiv). Otherwise, a decimal correct to 2 decimal places scores 1 (NumDecPlaces 2). Otherwise, a value within 0.001 scores 0.25.
FEEDBACK: A correct 2-decimal answer gets "Well done". Two mistakes are recognised for 0: integrating in y both times, and integrating in x both times. Both get the same message and a hint to rewrite the integral as an iterated one. The worked solution states Fubini's theorem, does the y integral with u = y² − kx, then the x integral, and gives the decimal value. The penalty is 0.1 per extra try.
KEYWORDS: double integrals; Fubini's theorem; iterated integrals; u-substitution; integrating exponentials, double integral, rectangle, Fubini, iterated integral, substitution, exponential

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
