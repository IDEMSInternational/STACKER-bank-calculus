GOAL: The student finds both first-order partial derivatives of a function of x and z made of an exponential times a square root, minus a quotient of linear terms.
DESCRIPTION: The student is given f(x,z) = e^(-x)*sqrt(`aa`*z^`nn` + `bb`*x^`mm`) - (`cc`*x + `dd`*z)/(`ee`*z + `ff`*x) and types df/dx and df/dz. There are two algebraic boxes.
STRUCTURE: Two independent boxes shown together, `ans1` marked by `prt1` and `ans2` by `prt2`.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd`, `ee` are nonzero integers from -5 to 5, and `ff` a nonzero integer from -8 to 8. The exponents are `nn` in 1..6 and `mm` in 1..5.
ANSWER TESTS: The intended answers are the product rule on the exponential-times-root term minus the quotient rule on the fraction: df/dx = -e^(-x)sqrt(...) + e^(-x)*`mm``bb`x^(`mm`-1)/(2sqrt(...)) - (`cc``ee` - `dd``ff`)z/(`ee`z+`ff`x)^2, and df/dz similarly. Each is tested by algebraic equivalence against `ta1` and `ta2`.
FEEDBACK: Each box scores 1 or 0, with no particular mistakes recognised. Penalty 0.1. The worked solution splits the function into its two terms, applies the product and quotient rules, and states each partial derivative.
KEYWORDS: partial derivatives; product rule; quotient rule; chain rule for a square root; derivative of the exponential, first order partial derivatives, product rule, quotient rule, square root, exponential, two variables

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
