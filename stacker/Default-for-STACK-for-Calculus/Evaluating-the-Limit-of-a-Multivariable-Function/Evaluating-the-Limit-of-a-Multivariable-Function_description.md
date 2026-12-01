GOAL: The student evaluates a two-variable rational limit at a point by checking that the denominator is not zero there and then applying the quotient law.
DESCRIPTION: The student sees lim_{(x,y)→(p,q)} (a x²y + b xy)/(c xy² + d y), with a reminder of the quotient law for limits. Three boxes follow: the limit of the denominator at the point (algebraic), the limit of the whole function (algebraic), and a dropdown completing "the limit of this function ..." with "exists" or "Doesn't exist".
STRUCTURE: Three parts are shown together, each with its own tree (`prt1`, `prt2`, `prt3`). None is marked from another answer.
RANDOMIZATION: `aa` is drawn from 1..6, `bb` from −6..6, `cc` from 2..5 and `dd` from 2..9. The point has `var_x` from 3..8 and `var_y` from 1..8, with `var_y` different from `var_x`. The denominator is always positive at the point.
ANSWER TESTS: Denominator: c·p·q² + d·q (`ta1`), any equivalent form (AlgEquiv). Whole limit: the value of the quotient at the point (`ta2`), any equivalent form, decimals allowed. Existence: the dropdown option built from `ta3a`. Each part scores 1 or 0.
FEEDBACK: No mistakes are recognised and no part has feedback. The worked solution substitutes the point into the denominator, notes it is non-zero, substitutes into the numerator, divides, and states that the limit exists with its value. The penalty is 0.1 per extra try.
KEYWORDS: limits of functions of two variables; quotient law for limits; continuity of polynomials; substitution, multivariable limit, quotient law, two variables, rational function, nonzero denominator, substitution

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
