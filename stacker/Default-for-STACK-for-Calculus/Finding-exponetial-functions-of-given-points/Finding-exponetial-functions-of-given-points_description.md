GOAL: The student finds exponential functions f(x) = C*a^x through two given points by forming and solving two equations in C and a.
DESCRIPTION: The student is given the points (1, y1) and (3, y2), with a JSXGraph plot of the points and a curve. They are asked for functions of the form C*a^x through both points and enter two functions, one in each of two algebraic boxes.
STRUCTURE: One part with two boxes, marked together by one tree (`prt1`), which compares the two answers as a set.
RANDOMIZATION: `y1` is an integer from 2 to 6, and `y2` = y1*k^2 with k an integer from 2 to 5. So a = k and C = y1/k.
ANSWER TESTS: The key is the set {`ta1`, `ta2`}, checked with the Sets test. `ta1` = (y1/k)*k^x. `ta2` = -(y1/k)*k^x.
FEEDBACK: The same answer in both boxes gets 0.5. If exactly one of the two answers is in the key, the student gets 0.5 and is told which one is right. The worked solution solves for a from the first point, substitutes into the second equation to get C^2, and gives C = ±y1/k. It then finds a = k for the positive C, notes that the negative C gives a "not defined" base, and still lists both functions.
KEYWORDS: exponential functions; substitution of points into a formula; solving simultaneous nonlinear equations, exponential function, two points, base, coefficient, simultaneous equations, graph through points

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
