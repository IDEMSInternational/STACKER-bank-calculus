GOAL: Find in exact form a 0/0 limit of (sqrt(x+1) - a)/(x - (a^2-1)) by multiplying by the conjugate.
DESCRIPTION: The student is asked for the limit as x tends to a^2-1 of (sqrt(x+1) - a)/(x - (a^2-1)), for example x to 8 of (sqrt(x+1)-3)/(x-8), in exact form, or NO if it does not exist; one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` is an integer 2 to 6; the limit point is aa^2 - 1.
ANSWER TESTS: The right answer is 1/(2*aa); algebraic equivalence. Decimals are allowed in the box, so an exact decimal such as 0.25 appears to be accepted, while a rounded one is not.
FEEDBACK: A wrong answer scores 0 and gets the conjugate method: multiply by sqrt(x+1)+aa, cancel the factor and evaluate 1/(sqrt(x+1)+aa). Its last line, however, gives the limit as 1/sqrt(aa^2-1), which is wrong. No general worked solution. Penalty 0.1.
KEYWORDS: limits, indeterminate forms, rationalising with the conjugate, square roots, fractions, limit, conjugate, rationalise, square root, indeterminate form, zero over zero, exact value

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
