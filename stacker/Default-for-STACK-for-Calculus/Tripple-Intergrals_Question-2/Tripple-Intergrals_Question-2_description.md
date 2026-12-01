GOAL: Evaluate an iterated triple integral whose middle limit depends on z, working from the inside out, and give the value to two decimal places.
DESCRIPTION: The student evaluates a triple integral, dx then dy then dz, of a function k*y*cos(z^p). The x limits are 0 to a whole number, the y limits are 0 to z or z^2, and the outer limit is shown as a whole number. The answer is one number to 2 decimal places, typed in one algebraic box.
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: The x upper limit `upper_limit_x` and the z upper limit `upper_limit_z` are each drawn from 1 to 3; the y upper limit `upper_limit_y` is z or z^2; the power `power_z` is 1, 3 or 5; the coefficient `coef_y` is 1 to 3.
ANSWER TESTS: The answer `ta` is the exact triple integral (x from 0 to `upper_limit_x`, y from 0 to `upper_limit_y`, z from 0 to `upper_limit_z`), turned into a decimal and rounded to 2 places. It is compared with AlgEquiv, so in practice the student has to type that same rounded number.
FEEDBACK: Full marks for the right value. Two mistakes get 0 marks with a comment: integrating in the order z, y, x instead of x, y, z (`mistake1`), and swapping the upper and lower limit of every integral (`mistake2`, which comes to minus the answer). A worked solution integrates step by step in x, then y, then z, and gives the rounded value.
KEYWORDS: triple integrals, iterated integration, variable limits of integration, substitution for a cosine of a power, rounding, triple integral, iterated integral, variable limits, order of integration, cosine, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
