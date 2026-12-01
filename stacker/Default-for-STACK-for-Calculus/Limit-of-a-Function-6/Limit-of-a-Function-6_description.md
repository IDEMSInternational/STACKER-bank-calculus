GOAL: Decide that |x-a|/(x-a) has no limit at x = a, because it is -1 to the left and 1 to the right.
DESCRIPTION: The student is asked for the limit as x tends to aa of abs(x-aa)/(x-aa), and told to give NO if no limit exists; one text box.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` is 1 to 9 with a random sign (`pm1`).
ANSWER TESTS: The right answer is the text "NO", compared loosely as a string (case and spaces ignored).
FEEDBACK: No message for a wrong answer. The general feedback is a worked solution: for x < aa the absolute value is -(x-aa) and the function is -1; for x > aa it is 1; the one-sided limits differ, so the limit does not exist. Penalty 0.1.
KEYWORDS: limits; one-sided limits; absolute value; piecewise constant functions, limit, absolute value, sign function, one-sided limits, jump discontinuity, does not exist

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
