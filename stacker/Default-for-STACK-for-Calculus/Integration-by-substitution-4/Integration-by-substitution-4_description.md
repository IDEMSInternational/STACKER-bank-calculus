GOAL: The student integrates x^(n−1) times a large power of (x^n + k) by letting u be the bracket.
DESCRIPTION: The student evaluates ∫ x^(n−1)(x^n + k)^m dx by substitution, for example ∫ x^2 (x^3 + 4)^75 dx, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with four nodes in a chain. The question text has no feedback tag for `prt1`; where its feedback shows is not visible here.
RANDOMIZATION: `coeff_contant` k is an integer from 1 to 9, `pwr` n from 1 to 5, and `power` m from 40 to 139.
ANSWER TESTS: The right answer is (x^n + k)^(m+1)/(n(m+1)) + c. Node 0 uses the Int test in x, quiet, which accepts any antiderivative with a constant of integration.
FEEDBACK: A derivative (`mistake_1`) gets 0. A missing constant (`mistake_2`) gets 0.5. An answer left in u, checked by the Int test in u against (1/n)·u^(m+1)/(m+1) + c, gets 0.5. A worked solution substitutes u = x^n + k, integrates (1/n)u^m and substitutes back.
KEYWORDS: integration by substitution; power rule; constant of integration, u-substitution, large power, polynomial, antiderivative, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
