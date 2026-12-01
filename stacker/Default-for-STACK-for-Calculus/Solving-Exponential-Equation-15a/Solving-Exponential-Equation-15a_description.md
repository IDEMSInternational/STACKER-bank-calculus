GOAL: The student solves e^(ax+b) = c for x by taking natural logarithms and rearranging, giving the value to 2 decimal places.
DESCRIPTION: The student sees an equation such as e^(3x+2) = 5 and types x rounded to 2 decimal places into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with a single node.
RANDOMIZATION: The coefficient `var_1` is a whole number from 2 to 6, the added constant `var_2` from 1 to 7 different from `var_1`, and the right-hand side `const_1` from 1 to 7 different from both.
ANSWER TESTS: The answer `ta_1` is (ln(`const_1`) - `var_2`)/`var_1` rounded to 2 decimal places, checked with NumDecPlaces at 2 places: the answer must be written with exactly 2 decimal places and match the rounded value.
FEEDBACK: Right gets 1, anything else 0 with no message; penalty 0.1 per wrong try. The worked solution takes ln of both sides, isolates the x term, writes x = ln(c)/a - b/a and gives the rounded value.
KEYWORDS: exponential equations; natural logarithm; linear equations; rounding to decimal places, exponential equation, natural logarithm, ln, solve for x, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
