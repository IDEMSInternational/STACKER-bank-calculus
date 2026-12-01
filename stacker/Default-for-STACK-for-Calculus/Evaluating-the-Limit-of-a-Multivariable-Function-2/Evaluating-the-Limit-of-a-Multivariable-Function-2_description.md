GOAL: The student evaluates a two-variable rational limit at a point, first confirming that the denominator does not vanish there.
DESCRIPTION: The student sees lim_{(x,y)→(p,q)} (a x²y + b xy)/(c xy² + d y), with a reminder of the quotient law for limits. Three boxes follow: the limit of the denominator (algebraic), the limit of the whole function (algebraic), and a dropdown completing "the limit of this function ..." with "Exists" or "Doesn't exist".
STRUCTURE: Three parts are shown together, each with its own tree (`prt1`, `prt2`, `prt3`). None is marked from another answer.
RANDOMIZATION: `aa` and `bb` are drawn from 1..3 and `cc` from 1..5. The y-coefficient of the denominator is `cc` plus 0..2. The point has `var_x` from 1..3 and `var_y` from 2..4. Every value is positive, so the limit always exists and is positive.
ANSWER TESTS: Denominator: c·p·q² + d·q (`ta1`), any equivalent form (AlgEquiv), decimals refused. Whole limit: the value of the quotient (`ta2`), any equivalent form, decimals refused. Existence: "Exists" in every variant. Each part scores 1 or 0.
FEEDBACK: None: no part has feedback and there is no worked solution. The penalty is 0.1 per extra try.
KEYWORDS: limits in two variables; limit of a quotient; polynomial continuity; substitution, multivariable limit, two-variable function, quotient, denominator, substitution, limit exists

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
