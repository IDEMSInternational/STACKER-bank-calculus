GOAL: The student checks the hypotheses of Rolle's theorem for a cubic on a closed interval and finds the points where its derivative is zero.
DESCRIPTION: The student is given a cubic f(x) on [`a`,`b`] built so that f(a) = f(b). They type f(a) and f(b), choose "=" and "satisfies" from two dropdowns, type f'(x), type the two solutions of f'(c) = 0 (exact, or to 2 decimal places), and finally type the value of c in (a,b) that Rolle's theorem promises. There are eight boxes.
STRUCTURE: All boxes are shown together, each with its own tree (`prt1` to `prt8`). The two roots (`ans6`, `ans7`) are meant to be accepted in either order. The final c (`ans8`) is marked against `ta7`, the second root.
RANDOMIZATION: `a` is an integer from -3 to 3 and `b` = `a` + 1..4. The cubic is `coef1`x^3 + `coef2`x^2 + t x + `coef3`, with `coef1` in 2..6, `coef2` in -9..9 (not `coef1`) and `coef3` in -5..5, and t solved so that f(a) = f(b). The dropdown options are shuffled.
ANSWER TESTS: f(a) and f(b) by equivalence. Dropdowns: "=" and "satisfies", the same in every variant. f'(x) by equivalence. The roots: `ta6` and `ta7` exactly, swapped, or to 2 decimal places. Final c: `ta7` exactly or to 2 decimal places.
FEEDBACK: No mistakes get their own messages; the extra nodes are quiet. Penalty 0.1. The worked solution checks the conditions, differentiates, "factorises" f'(c) and gives both roots, then names the second root as the c of Rolle's theorem.
KEYWORDS: Rolle's theorem; continuity and differentiability; derivatives of polynomials; solving quadratic equations, Rolle's theorem, critical point, derivative equals zero, cubic, closed interval, hypotheses

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
