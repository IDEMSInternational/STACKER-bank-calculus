GOAL: The student evaluates a logistic model to find how many people started a rumour and how many have heard it after a number of days.
DESCRIPTION: The student is given N(t) = a1/(1 + a2·e^(−a3 t)), the number of people who have heard a rumour after t days, and told to round to the nearest whole number. Part a asks how many people started it (N(0)). The second, unlabelled part asks how many have heard it after a stated number of days, written as a word ("five days"). Each part has one algebraic box.
STRUCTURE: Two boxes, each with its own single-node tree, marked independently.
RANDOMIZATION: `a1` is 400 to 1500 in steps of 100, `a2` a whole number from 40 to 85, `a3` one of 0.3 to 0.9, and `a4` (the day) from 1 to 10.
ANSWER TESTS:
- Part a: round(a1/(1+a2)).
- Part b: round(N(a4)).
Both are whole numbers tested with AlgEquiv, so the answer must be the exact rounded integer. Floats are forbidden.
FEEDBACK: 1 or 0 per box, with no messages. The worked solution substitutes t = 0 and t = a4 step by step and gives the rounded counts.
KEYWORDS: logistic functions; evaluating exponential expressions; rounding to whole numbers, logistic model, rumor spread, exponential, initial value, word problem, rounding

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
