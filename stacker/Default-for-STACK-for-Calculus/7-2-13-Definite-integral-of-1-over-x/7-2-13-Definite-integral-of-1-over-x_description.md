GOAL: The student evaluates a definite integral of a multiple of 1/x between two positive whole-number limits, as a decimal.
DESCRIPTION: "Compute the following integral": ∫ from l to u of numer/x dx, for example ∫_3^8 5/x dx. There is one algebraic box, labelled "(3 decimal places)", and floats are allowed.
STRUCTURE: One part, one box, one tree (`prt1`) with four nodes.
RANDOMIZATION: `numer` is a whole number from 1 to 9, `l_limit` from 1 to 10, and `u_limit` = `l_limit` + 1 to 10, so the upper limit is always above the lower one.
ANSWER TESTS: The key `ta` is numer·(ln u − ln l) rounded to 3 decimal places. It is tested with AlgEquiv against that rounded decimal, with no tolerance, so the value must match to 3 dp. The exact log form appears not to match the rounded decimal.
FEEDBACK: Three named mistakes, each scored 0. Answering `inf` or `infinity` gets the explanation that the power rule ∫x^r dx = x^(r+1)/(r+1) fails at r = −1; both nodes give the same text. Answering the derivative −numer/x^2 gets "you differentiated instead of integrating". The worked solution shown afterwards gives the general result for a/x on [b, c] (computed with `assume`), then numer·(ln u − ln l) and the rounded value.
KEYWORDS: definite integrals; ln x as the antiderivative of 1/x; laws of logarithms; rounding to decimal places, definite integral, reciprocal function, 1/x, natural logarithm, ln, decimal answer

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
