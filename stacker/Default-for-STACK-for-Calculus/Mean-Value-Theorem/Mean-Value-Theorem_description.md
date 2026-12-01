GOAL: The student finds the right endpoint p at which g(p) = g(0) = 0 for a cubic, so that a stationary point is guaranteed in (0, p), and names the theorem used.
DESCRIPTION: The student sees g(x) = b x^3 - a x on 0 <= x <= p with g(0) = 0. They must give the value of p, in exact form (algebraic box), needed to justify a stationary point. They then choose the theorem from two radio options, "Mean Value Theorem" and "fundamental theorem", although the text says "type in the name".
STRUCTURE: There are two parts, shown together, each with its own tree (`prt1`, `prt2`).
RANDOMIZATION: `aa` is one of 12, 16 or 20, and `bb` is drawn from 2 to 5. p is 2 when a/b = 4; otherwise it is a surd. The order of the radio options is shuffled.
ANSWER TESTS: Part 1 expects p = sqrt(a/b), and any equivalent exact form counts. Nodes checking 2 and 4 decimal places follow, but decimals are refused by the box. Part 2 expects "Mean Value Theorem".
FEEDBACK: There is no feedback beyond right or wrong. The worked solution differentiates, finds c = sqrt(a/(3b)) where g' = 0, uses g(p) = g(0) to get p = sqrt(a/b), and checks that 0 < c < p. The penalty is 0.1 a try.
KEYWORDS: mean value theorem; stationary points; derivatives of polynomials; solving cubic equations; surds, mean value theorem, stationary point, cubic, derivative zero, closed interval, exact surd

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
