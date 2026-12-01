GOAL: The student solves an equation with a logarithm of a logarithm by exponentiating twice, giving x to 2 decimal places.
DESCRIPTION: The student sees an equation such as ln(ln(4x)) = 0.3e and types x rounded to 2 decimal places into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with a single node.
RANDOMIZATION: `var_1` (the coefficient of x) is 1 to 10 and `var_2` a decimal from 0.1 to 0.6 in steps of 0.1, multiplying e on the right-hand side.
ANSWER TESTS: The answer `ta_1` is e^(e^(`var_2` e))/`var_1` rounded to 2 decimal places, checked with NumDecPlaces at 2 places.
FEEDBACK: Right gets 1, anything else 0 with no message; penalty 0.1 per wrong try. The worked solution exponentiates once to get ln(`var_1` x) = e^(`var_2` e), again to get `var_1` x, divides by `var_1`, and gives the rounded value.
KEYWORDS: natural logarithm, composed logarithms, e to the power as inverse of ln, rounding to decimal places, nested logarithm, ln of ln, double exponential, solve for x, logarithmic equation, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
