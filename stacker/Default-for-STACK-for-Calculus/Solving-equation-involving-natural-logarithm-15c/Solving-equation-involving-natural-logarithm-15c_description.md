GOAL: The student solves an equation in which the same natural log term appears twice, by collecting the logs and exponentiating, giving x to 2 decimal places.
DESCRIPTION: The student sees an equation such as ln(3x) + ln(3x) - 2 = 6 and types x rounded to 2 decimal places into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with a single node.
RANDOMIZATION: `var_2` (the coefficient inside the log) is an odd number from 1 to 9, `var_3` 1 to 5, and `const_1` 2 to 8 (built from `var_1`, 2 to 4).
ANSWER TESTS: The answer `ta_1` is e^((`const_1` + `var_3`)/2)/`var_2` rounded to 2 decimal places, checked with NumDecPlaces at 2 places.
FEEDBACK: Right gets 1, anything else 0 with no message; penalty 0.1 per wrong try. The worked solution adds `var_3`, writes the two logs as 2 ln(...), halves, exponentiates and divides by `var_2`, then gives the rounded value.
KEYWORDS: natural logarithm, collecting like terms, e to the power as inverse of ln, rounding to decimal places, natural logarithm, ln equation, solve for x, logarithmic equation, exponentiate, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
