GOAL: The student decides that a two-variable rational limit exists by direct substitution and gives the limits of the numerator, the denominator and the quotient.
DESCRIPTION: The student sees the limit as (x,y) → (x0,y0) of (a x^2 y + b x y)/(c x^2 + d) and clicks Yes or No. Clicking Yes reveals three algebraic boxes: the limit of the numerator, the limit of the denominator and the limit of the whole fraction.
STRUCTURE: A hidden input `ans_yn1`, set by the buttons, is marked by `prtyn1`. The three revealed boxes are marked by one chained tree `prt1`, in order: numerator, then denominator, then quotient.
RANDOMIZATION: `a1` from 1 to 10, `bb` from 1 to 6, `cc` from 1 to 8, `dd` from 0 to 8; `value_of_x` from -5 to 5 but not 0, and `value_of_y` from -5 to 5. The denominator is always positive at the point, so the limit always exists.
ANSWER TESTS: Yes (true); the numerator value, the denominator value and their quotient, each any equivalent form.
FEEDBACK: No named mistakes. The worked solution substitutes the point into the numerator and denominator.
KEYWORDS: limits of functions of two variables, continuity of rational functions, direct substitution, limit, two variables, multivariable limit, rational function, substitution, limit exists

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
