GOAL: The student evaluates a definite integral of a simple polynomial between two whole-number limits.
DESCRIPTION: "Evaluate the integral" ∫ from a to b of a polynomial, for example ∫_7^3 (4x^2 + 4) dx, with one algebraic box. Floats are allowed. Despite the title, the exact value is asked.
STRUCTURE: One part, one box, one tree with two nodes.
RANDOMIZATION:
- `a` is a whole number from 0 to 9, and `b` from 1 to 10 but not equal to `a`, so the upper limit can be below the lower one.
- `power` is 0 to 4.
- The integrand is one of x^p, x^p + x^2 + x, x^p + x + a, b·x^p, x^p − a and b·x^p + a.
ANSWER TESTS: The exact value of the integral, tested with AlgEquiv, so any equivalent form counts.
FEEDBACK: A reversed sign (the integral from b to a) gets 0.25 and "You seem to have subtracted the higher limit from the lower limit", with F(b) − F(a) recalled. The worked solution finds the antiderivative and evaluates F(b) − F(a).
KEYWORDS: antiderivatives of polynomials; fundamental theorem of calculus, definite integral, polynomial, antiderivative, F(b)-F(a), limits of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
