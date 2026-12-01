GOAL: The student solves a logarithmic inequality a ln x > -b for x, giving the bound exactly and the solution set as an interval.
DESCRIPTION: The student sees an inequality such as 4 log(x) > -6, told to leave the answer exact and that infinity is typed as inf. Two algebraic boxes follow "x >": the first takes the exact lower bound, the second the solution set in interval notation (the hint shows a two-element list [?,?]). Decimals are not accepted.
STRUCTURE: Two boxes, each marked by its own tree (`prt1` for the bound, `prt2` for the interval), shown together; `sol4` is built from `sol3`.
RANDOMIZATION: `coeff_lhs` is a whole number from 2 to 9 and `coeff_rhs` from 4 to 7.
ANSWER TESTS: Both trees use algebraic equivalence. `prt1` compares the bound with `sol3`, which is 1/e^(-`coeff_rhs`/`coeff_lhs`), that is e^(`coeff_rhs`/`coeff_lhs`). `prt2` compares the interval with the list `sol4` = [`sol3`, inf].
FEEDBACK: Each box gets 1 or 0. A wrong interval gets the message that infinity should come after the real value and to check the worked solution. Penalty 0.1 per wrong try. The worked solution divides by the coefficient, writes x > e^(-b/a), then x > `sol3`, then the interval `sol4`.
KEYWORDS: logarithmic inequalities; natural logarithm; exponential function; interval notation, logarithmic inequality, ln, exponential, solve inequality, interval notation, exact form

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
