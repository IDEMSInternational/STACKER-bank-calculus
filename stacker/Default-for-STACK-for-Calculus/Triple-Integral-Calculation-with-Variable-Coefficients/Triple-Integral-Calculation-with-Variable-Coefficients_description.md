GOAL: The student evaluates an iterated triple integral of a polynomial in x, y and z with constant limits, working from the inside out, and gives the value to 2 decimal places.
DESCRIPTION: The student sees the integral over x from a to a+1, y from b to b+5 and z from c to c-1 of p x^i y^j + q z^k, integrating dz dy dx, and types the value to 2 decimal places in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `lower_x`, `lower_y`, `lower_z` are each -1, 0 or 1; the upper limits are `lower_x` + 1, `lower_y` + 5 and `lower_z` - 1 (so the z integral runs from a higher to a lower limit). The powers `power_x`, `power_y`, `power_z` are 1 to 3 and the coefficients `coeff_xy`, `coeff_z` nonzero whole numbers from -5 to 5.
ANSWER TESTS: The answer `ta` is the exact value `ta1` rounded to 2 decimal places, compared by algebraic equivalence, so the student must give that rounded number.
FEEDBACK: Right gets 1. Reversing every limit (`mistake2`) and swapping the x and z limits (`mistake3`) are meant to get 0 with a message. An answer within 0.01 of `ta` that is not the 2-decimal value gets 0.25 with a message that it is not to the right number of decimal places. Penalty 0.1 per wrong try. The worked solution does the z, then y, then x integration, showing each antiderivative and result, and the rounded value.
KEYWORDS: triple integrals, iterated integration, power rule for integrals, definite integrals with constant limits, rounding, triple integral, iterated integral, multiple integration, polynomial integrand, box region, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
