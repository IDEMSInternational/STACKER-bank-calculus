GOAL: The student compares two exponential population models: which grows faster, which starts larger and by how much, and their values and difference after some years.
DESCRIPTION: The student is given A(t) = initial_A (baseA)^t and B(t) = initial_B (baseB)^t. a) radio: which forest grows faster; b) radio: which had more trees initially and by how many; c) after `years` years, three algebraic boxes for A(years), B(years) and their difference, rounded to whole numbers, then a radio: which forest has more trees.
STRUCTURE: Six boxes shown together, each marked on its own.
RANDOMIZATION: `baseA` is a number from about 1.001 to 2.005 raised to a power just above 2, `baseB` one from 2.006 to 3.001 raised to a small power (`powerb`, drawn with rand_with_prohib between 0.1 and 0.5), both to 3 decimal places; `initial_A` from 50 to 200 in steps of 5; `initial_B` from 50 to 200, not equal to it; `years` from 2 to 6; the radio options are shuffled. Either forest may grow faster, start larger or end larger.
ANSWER TESTS: The radio parts need the right option. A(years), B(years) and the difference of the two rounded values are each accepted within 1 (NumAbsolute, 1).
FEEDBACK: None beyond right or wrong. The worked solution compares the bases, evaluates both at t = 0 and at t = `years`, and gives the difference and the larger forest.
KEYWORDS: exponential functions; growth factor as the base; evaluating at t = 0 and at a given t; rounding, exponential growth, population model, growth factor, forest, compare, initial value, evaluate

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
