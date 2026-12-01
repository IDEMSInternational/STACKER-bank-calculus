GOAL: The student finds the limit of the fixed number sin(c*pi) divided by x, noticing that it has no finite value at 0.
DESCRIPTION: The student evaluates the limit of sin(var_1*pi)/x as x tends to 0 or 1, where var_1 is a half-odd number such as 5/2, and types the answer into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `var_1` is drawn from 3/2, 5/2, ... up to 21/2, so the numerator is 1 or -1. `var_limit` is 0 or 1.
ANSWER TESTS: At 1 the answer is the number ±1 (AlgEquiv). At 0 the key `ta` is the text string "undefined".
FEEDBACK: Right or wrong only. At 0 the worked solution says f is undefined at 0. At 1 it reduces var_1*pi by periodicity, gives it in degrees, and divides by 1.
KEYWORDS: limits; sine at half-odd multiples of pi; periodicity of sine; division by zero; limits that do not exist, limit, sine, periodicity, pi, undefined, division by zero, substitution

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
