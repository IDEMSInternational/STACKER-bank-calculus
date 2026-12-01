GOAL: The student shows that sin(ax)/x has no value at 0, tabulates it near 0 to 3 significant figures and reads off its limit.
DESCRIPTION: The student is given f(x) = sin(ax)/x, told to use radians, to give answers to 3 significant figures and to type NO where a part has no solution. Part 1 asks for f(0) in a string box, and the expected answer is NO. Part 2 is a table of f at x = −0.25, 0.25, −0.1, 0.1, −0.01 and 0.01, with six numerical boxes. Part 3 asks for lim_{x→0} f(x) in an algebraic box.
STRUCTURE: Eight boxes are shown together, each with its own tree (`prt1` to `prt8`). None is marked from another answer.
RANDOMIZATION: `aa` is drawn from 3..7.
ANSWER TESTS: Part 1: the string "NO" (String test). Table: each value of f to exactly 3 significant figures (NumSigFigs 3). Limit: `aa`, any equivalent form, after a first check that sends the answer NO to a 0 score.
FEEDBACK: A wrong f(0) gets the explanation that sin(a·0)/0 divides by zero. Each wrong table entry gets the substitution written out with the correct value. Answering NO for the limit gets "There is a limit in this case." Any other wrong limit gets the value read from the table. There is no worked solution. The penalty is 0.1 per extra try.
KEYWORDS: limits; division by zero; evaluating sine in radians; significant figures; estimating limits from a table, limit, table of values, sin(ax)/x, undefined, significant figures, radians, numerical estimate

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
