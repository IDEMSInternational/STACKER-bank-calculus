GOAL: The student evaluates an iterated triple integral of y cos(z^p) in which the y limit depends on z, and gives the value to 2 decimal places.
DESCRIPTION: The student sees a triple integral, integrating dx dy dz, of c y cos(z^p), with x from 0 to a, y from 0 to z or z^2, and z from 0 to an upper limit, and types the value to 2 decimal places in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `upper_limit_x` and `upper_limit_z` are each 1 to 3, independently; `upper_limit_y` is z or z^2; `power_z` is 1, 3 or 5; `coef_y` is 1 to 3.
ANSWER TESTS: The answer `ta` is the exact triple integral (x from 0 to `upper_limit_x`, y from 0 to `upper_limit_y`, z from 0 to `upper_limit_z`) rounded to 2 decimal places, compared by algebraic equivalence.
FEEDBACK: Right gets 1. Reversing every limit (`mistake2`, the negative of the answer) gets 0 and a message about interchanged limits. Integrating in the opposite order (`mistake1`) is meant to get 0 and a message about the order. Penalty 0.1 per wrong try. The worked solution integrates in x, then y, then z, and gives the rounded value.
KEYWORDS: triple integrals, iterated integration, variable limits of integration, substitution for a cosine of a power, rounding, triple integral, iterated integral, variable limits, order of integration, cosine, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
