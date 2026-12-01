GOAL: Recall the two standard definitions of e, give its value to five decimal places, and say what the natural logarithm is.
DESCRIPTION: (a) Tick every true definition of e (checkboxes, three options): the limit of (1 + 1/n)^n, and the series 1 + 1/1! + 1/2! + ..., both true; and a false one about natural numbers raised to factorial powers. (b) Type e to 5 decimal places in an algebraic box (2.71828). (c) Pick, with radio buttons, what the natural logarithm is: the logarithm to base e, against two wrong statements about base 10.
STRUCTURE: Three parts shown together with trees `prt1`, `prt2`, `prt3`. They are meant to be independent, but `prt2` also reads `ans3`, so (b) is marked only once (c) is answered.
RANDOMIZATION: The order of the options in (a) is shuffled. In (c), two of three wrong statements are drawn and shuffled with the right one.
ANSWER TESTS: (a) exactly the two true options. (b) 2.71828, checked with NumDecPlaces at 5 places. (c) the base-e option.
FEEDBACK: (a) Full marks for exactly the two true options. Otherwise 0.25 for each true option ticked, and ticking the false option adds 0 with a comment correcting it ("reciprocals" of factorials). (b) A value right to 4 places (2.7183) gets 0.5, with a comment to give 5 places. A node meant to catch the exact e compares `ans3` instead of `ans2`, so it never fires. (c) Right or wrong only. The worked solution gives both definitions of e, its value, and examples of ln.
KEYWORDS: the number e as a limit and as a factorial series, decimal approximation, natural logarithm as log to base e, Euler's number, constant e, compound interest limit, factorial series, natural logarithm, ln, decimal places

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
