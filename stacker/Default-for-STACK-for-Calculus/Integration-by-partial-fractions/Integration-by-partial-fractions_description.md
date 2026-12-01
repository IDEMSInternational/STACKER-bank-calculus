GOAL: Integrate an improper rational function by dividing out a linear part and splitting the remainder into two linear partial fractions.
DESCRIPTION: The student is given a single rational function (a cubic over a product of two linear factors) and types its antiderivative in one algebraic box.
STRUCTURE: One part.
RANDOMIZATION: `f_1` is an integer from 1 to 5, `A` from 1 to 8 (with `B` = -`A`), `f_3` a nonzero integer from -5 to 5, `f_4` an integer from -5 to 10 other than 0 and `f_3`, `f_5` from 2 to 5, and `coef_x` 1 or 2. The integrand is x - `f_1` + `coef_x`(`A`/(`f_5`x+`f_3`) - `A`/(`f_5`x+`f_4`)), combined into one fraction.
ANSWER TESTS: The Int test in x against the antiderivative + c: any antiderivative with a constant of integration.
FEEDBACK: Right or wrong only, with the Int test's own messages. The worked solution does the long division, finds A and B by cover-up, and integrates to logarithms.
KEYWORDS: polynomial division; partial fractions with distinct linear factors; integral of 1/(ax+b) as a log; constant of integration, partial fractions, rational function, long division, logarithm, linear factors, integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
