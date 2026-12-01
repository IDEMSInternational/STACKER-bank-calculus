GOAL: Evaluate a 0/0 limit of a rational function with L'Hopital's rule.
DESCRIPTION: The student is asked to use L'Hopital's rule for the limit as x tends to aa of (x-aa)(x-bb) / ((x-aa)(x-cc)(x-dd)), shown expanded, for example (x^2-5x+6)/(x^3-...); one algebraic box takes the value.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` is an integer 1 to 6; `bb`, `cc`, `dd` are integers -5 to 5, none equal to aa, with cc avoiding abs(bb) and dd avoiding abs(bb) and abs(cc).
ANSWER TESTS: The right answer is (aa-bb)/((aa-cc)(aa-dd)), the derivatives' ratio at aa; algebraic equivalence, any equivalent form, decimals refused.
FEEDBACK: No message for a wrong answer. The general feedback is a worked solution: substituting gives 0/0, the derivatives of numerator and denominator are found and evaluated at aa. Penalty 0.1.
KEYWORDS: indeterminate forms, L'Hopital's rule, differentiating polynomials, evaluating limits, L'Hopital's rule, limit, indeterminate form, zero over zero, rational function, derivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
