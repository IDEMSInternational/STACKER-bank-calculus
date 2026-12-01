GOAL: The student evaluates a two-variable rational limit at a point: first checking that the denominator does not tend to zero, then taking the quotient of the limits, then saying that the limit exists.
DESCRIPTION: The student sees the limit of (a x^2 y + b x y)/(c x y^2 + k y) as (x,y) tends to (x0, y0), with a reminder of the quotient rule for limits. The steps are filled in: the denominator's limit (algebraic box), the whole limit (algebraic box), and a dropdown choosing "Exists" or "Doesn't exist".
STRUCTURE: There are three parts, all shown together, each with its own tree (`prt1`, `prt2`, `prt3`). Each part is marked on its own.
RANDOMIZATION: `aa` is drawn from 1 to 3. `bb` is redrawn from 0 to 2, since a second line replaces the first draw. `cc` is drawn from 1 to 5. The denominator's y coefficient is `cc` plus a separate draw from 0 to 2. The point has `var_x` from 1 to 3 and `var_y` from 2 to 4. The point always has positive coordinates, so the denominator is never zero and the limit always exists.
ANSWER TESTS: Part 1 expects the denominator's value at the point, `ta1`. Part 2 expects the value of the limit, `ta2`. Both use algebraic equivalence, and decimals are refused. Part 3 expects the option marked true in `ta3`, which is "Exists" in every variant.
FEEDBACK: There is no feedback beyond right or wrong. The worked solution substitutes the point into the denominator, takes the quotient of limits, and states that the limit exists. The penalty is 0.1 a try.
KEYWORDS: limits in two variables; quotient rule for limits; evaluating polynomials, multivariable limit, two variables, quotient of limits, denominator, rational function, existence of limit

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
