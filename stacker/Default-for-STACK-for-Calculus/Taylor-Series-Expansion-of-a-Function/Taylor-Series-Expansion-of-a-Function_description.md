GOAL: The student finds the Maclaurin polynomial of degree 4 of a function by taking four derivatives, evaluating them at 0 and assembling the terms.
DESCRIPTION: The student sees f(x), one of ln(a + bx), x^a e^(bx^3), or sin(cx) or cos(cx). Step 1: type f', f'', f''', f'''' and the value of each at 0 (eight algebraic boxes). Step 2: type the Maclaurin polynomial up to order 4. Exact answers only; decimals are not accepted.
STRUCTURE: Nine boxes shown together, each with its own tree (`prt1` to `prt9`). Later steps use the earlier results but are marked against fixed answers.
RANDOMIZATION: `func` is picked from `func1` (ln(`aa` + `bb` x)), `func2` (x^`aa` e^(`bb` x^3)) and `func3` (sin or cos of `coef_x` x). `aa` is 1 to 4, `bb` 1 to 5 different from `aa`, `coef_x` 1 to 4, and `trig` is sin or cos.
ANSWER TESTS: All use algebraic equivalence: the derivatives `f_x`, `f1_x`, `f2_x`, `f3_x`, their values at 0, and the polynomial `ta` = f(0) + f'(0) x + f''(0) x^2/2! + f'''(0) x^3/3! + f''''(0) x^4/4!.
FEEDBACK: Each box gets 1 or 0. For the first derivative, giving the second derivative instead is recognised, and for the second derivative, giving the first; each gets 0 and a message about swapping them. Penalty 0.1 per wrong try. The worked solution lists the four derivatives, their values at 0, the Maclaurin formula and the resulting polynomial.
KEYWORDS: derivatives of log, exponential and trigonometric functions, product and chain rules, Maclaurin series, factorials, Maclaurin series, Taylor series about zero, Taylor polynomial, higher derivatives, series expansion, fourth order

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
