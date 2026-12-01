GOAL: The student finds the antiderivative of k·sin(at)·cos(bt) using the product-to-sum identity.
DESCRIPTION: Evaluate ∫ k·sin(at)·cos(bt) dt, with the variable t. There is one algebraic box for the antiderivative with its constant.
STRUCTURE: One part. The tree is named `ans1`, like the input.
RANDOMIZATION: `rdm1` is an integer from 2 to 70, `rdm2` from 1 to 49, and `rdm3` an even number from 2 to 26. a and b can be equal.
ANSWER TESTS: The key `ta` is int(p, t) + c. The input's own test is AlgEquiv, so the constant must be written as c and the form must be algebraically equal to Maxima's.
FEEDBACK: No mistakes are recognised. Penalty 0.1. The worked solution uses sin A cos B = ½[sin(A+B) + sin(A−B)] and integrates. Its first line misplaces the ½: it multiplies only the first sine.
KEYWORDS: product-to-sum identities; integrals of sine; indefinite integrals; constant of integration, indefinite integral, product to sum, sin cos, trigonometric identity, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
