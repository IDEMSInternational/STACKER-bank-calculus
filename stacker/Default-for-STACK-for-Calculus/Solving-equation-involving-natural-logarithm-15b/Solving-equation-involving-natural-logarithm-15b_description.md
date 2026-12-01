GOAL: The student solves a linear equation in x that contains the natural logarithm of a number, giving x to 2 decimal places.
DESCRIPTION: The student sees an equation such as ln(5) - 3x = -6 and types x rounded to 2 decimal places into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with a single node.
RANDOMIZATION: `var_1` (the coefficient of x) is 2 to 4, `var_2` (inside the logarithm) an odd number from 1 to 9, and `const_1` a negative whole number from -2 to -8.
ANSWER TESTS: The answer `ta_1` is (ln(`var_2`) - `const_1`)/`var_1` rounded to 2 decimal places, checked with NumDecPlaces at 2 places.
FEEDBACK: Right gets 1, anything else 0 with no message; penalty 0.1 per wrong try. The worked solution moves ln(`var_2`) across, divides by -`var_1`, and gives the rounded value.
KEYWORDS: linear equations; natural logarithm values; rounding to decimal places, natural logarithm, linear equation, solve for x, decimal places, ln

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
