GOAL: The student evaluates a limit of a quotient, using the conjugate of a root or by factoring a difference of squares.
DESCRIPTION: The student evaluates the limit, as the variable tends to 0, 1 or 2, of either (sqrt(v^2+k^2)-k)/v^2 or (v-k)/(v^2-k^2), and types the value into one algebraic box. The text says to give a fraction or a value correct to 2 decimal places.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: k (`var_1`) is drawn from 1 to 10 and the limit point from 0 to 2. The variable letter is chosen from x, y, t, z, r. Which of the two expressions is used is chosen with equal chance.
ANSWER TESTS: The answer is `ta`: 1/(sqrt(p^2+k^2)+k) for the root form, 1/(p+k) for the other, where p is the limit point. Node 0 uses AlgEquiv for the exact value. Node 1 uses NumDecPlaces with 2, so a value given to exactly 2 decimal places also gets full marks.
FEEDBACK: Right or wrong only. The worked solution multiplies by the conjugate, or factors and cancels, then substitutes and rounds.
KEYWORDS: limits; indeterminate form 0/0; rationalising with a conjugate; difference of two squares; factoring and cancelling; direct substitution; rounding to decimals, limit, conjugate, rationalise, square root, difference of squares, factor, cancel, indeterminate

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
