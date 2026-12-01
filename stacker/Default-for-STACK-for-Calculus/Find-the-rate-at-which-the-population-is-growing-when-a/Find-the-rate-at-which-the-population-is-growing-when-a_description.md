GOAL: The student differentiates a population model with a rational term, using the quotient rule, and gives its growth rate at a given hour to 2 decimal places.
DESCRIPTION: The text says that a population of N bacteria is introduced and grows as p(t) = N(c + a t/(b + t^2)), with t in hours. The student gives the rate of growth at t = d, to 2 decimal places, in one numerical box.
STRUCTURE: One part, one box, one tree `prt1` with two nodes.
RANDOMIZATION: `a_1` (N) is from 300 to 15000 in steps of 100. `aa` is from 1 to 10, `bb` from 40 to 99, `cc` from -5 to 5 but not 0, and `dd` (the hour) from 1 to 5. Because bb ≥ 40 > t^2, the rate is always positive.
ANSWER TESTS: The right answer is p'(d) = N·a(b - d^2)/(b + d^2)^2. Node 0 (NumDecPlaces, 2) gives full marks to the correct value written with exactly 2 decimal places. Otherwise node 1 (NumAbsolute, 0.01) gives 0.7 for an answer within 0.01 of the exact value, for example one given with a different number of decimals.
FEEDBACK: A near answer gets 0.7 and a message saying it is correct within ±0.01. Everything else gets 0. Each wrong try costs a penalty of 0.1. The worked solution applies the quotient rule to a t/(b+t^2), states p'(t) and evaluates it at t = d, then rounds to 2 decimal places.
KEYWORDS: quotient rule, rate of change as a derivative, evaluating a derivative at a point, rounding to decimal places, rate of change, population growth, bacteria, derivative, quotient rule, application, word problem

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
