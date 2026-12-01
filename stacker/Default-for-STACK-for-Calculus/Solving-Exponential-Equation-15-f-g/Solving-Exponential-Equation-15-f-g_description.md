GOAL: The student solves a simple or a nested exponential equation for x with natural logarithms and gives the value to 2 decimal places.
DESCRIPTION: The student sees one equation, either e^x = c or e^(e^x) = c with c a small whole number, and types x rounded to 2 decimal places into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `eqn` is picked at random between `eqn_1` (e^x = `const_1`, with `const_1` from 2 to 8) and `eqn_2` (e^(e^x) = `const_2`, with `const_2` a whole number from 1 to 7 different from `var_1`, `var_2` and `const_1`). `var_1` is 2 to 4 and `var_2` an odd number from 1 to 9; `var_2` is used only to rule out values of `const_2`.
ANSWER TESTS: The answer is `ta_1`, the exact solution (ln c, or ln(ln c)) rounded to 2 decimal places. `prt1` checks it with NumDecPlaces at 2 places, so the answer must be written with exactly 2 decimal places and agree with the rounded value.
FEEDBACK: If the decimal check fails, the tree checks whether the answer is the exact value `ta` (for example ln(5)); that gets 0.5 and the message that the answer was not given as a decimal. Any other answer gets 0 with no message. Penalty 0.1 per wrong try. The worked solution shows the steps for whichever equation was drawn: x = ln c, or e^x = ln c and then x = ln(ln c), with the rounded value.
KEYWORDS: exponential equations; natural logarithm; rounding to decimal places, exponential equation, natural logarithm, ln, solve for x, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
