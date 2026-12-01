GOAL: The student evaluates a definite integral of t (t^2 - k)^m with the substitution u = t^2 - k.
DESCRIPTION: The student evaluates the integral of t(t^2 - k)^p (t^2 - k) dt between consecutive integers, 0 to 1 or 1 to 2, with the hint "use u = t^2 - k". There is one algebraic box for the exact value. The word int is forbidden, the answer must be in lowest terms and the answer type is checked.
STRUCTURE: A single part, marked by the tree `Result`.
RANDOMIZATION: `rdm1` is 1 or 2 and `rdm2` = `rdm1` - 1, so the interval is [0, 1] or [1, 2]. `rdm3` is an integer from 2 to 4 (the power) and `rdm4` is an integer from 1 to 4 (the constant k).
ANSWER TESTS: The exact value of the definite integral, accepted in any algebraically equivalent form.
FEEDBACK: If the derivative of the student's answer equals the integrand, i.e. the answer is the antiderivative not yet evaluated, it gets 0 marks and a note that a number is wanted. The worked solution makes the substitution, integrates in u, substitutes back, and evaluates F at the two limits.
KEYWORDS: u-substitution; power rule; back-substitution or changed limits; definite integrals, u-substitution, definite integral, polynomial, t(t^2-k)^n, fundamental theorem of calculus

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
