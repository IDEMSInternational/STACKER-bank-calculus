GOAL: The student splits k/((x+a)(x-b)) into two partial fractions and uses them to integrate the expression.
DESCRIPTION: Part 1 writes k/(x^2 + (a-b)x - ab) as a sum of two fractions, in two algebraic boxes joined by "+". Part 2 integrates the expression, in one algebraic box.
STRUCTURE: There are two parts, shown together, with one tree each. `prt1` marks both fraction boxes together. `prt2` gives credit for integrating the student's own part 1 fractions correctly, so it needs all three boxes filled.
RANDOMIZATION: `aa` is drawn from 1 to 5, `bb` from 1 to 5 with `aa` left out, and the numerator `zz` from -7 to 7 with 0 left out.
ANSWER TESTS: Part 1 expects A/(x+a) + B/(x-b), with A = -k/(a+b) and B = k/(a+b). Full marks need the sum to match in form up to order (EqualComAss). Part 2 expects B ln(x-b) + A ln(x+a) + c, by STACK's integration test, with any constant.
FEEDBACK:
- Part 1: a sum equivalent to the expression but not split into partial fractions gets 0.5 and a message. Exactly one right fraction gets 0.5 and a message naming the right and wrong ones. Neither right gets 0 and "none of your answers are correct".
- Part 2: a right integral with no constant gets 0.5. The partial fractions handed in unintegrated get 0. A correct integral of the student's own wrong part 1 fractions gets 0.5, with or without the constant.
- The worked solution finds A and B by substituting the roots, and integrates term by term.
- The penalty is 0.1 a try.
KEYWORDS: partial fractions; cover-up method; integrals giving logarithms; constant of integration, partial fractions, decomposition, integration, logarithm, rational function, distinct linear factors

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
