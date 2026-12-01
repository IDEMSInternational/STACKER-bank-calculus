GOAL: The student evaluates the integral of a constant over a power of a linear expression between consecutive whole numbers, substituting u and changing the limits.
DESCRIPTION: The student evaluates ∫ from L to L+1 of k/(a·x − k)^n dx by substitution, for example ∫_3^4 5/(−2x − 5)^2 dx, and types the value in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with four nodes in a chain.
RANDOMIZATION: The lower limit `lower` is an integer from 1 to 9, and the upper limit is one more. `coeff_x` is an integer from −8 to 8 other than 0, `constant` from 1 to 9, and `power` 2 or 3. The whole block of draws is written twice, so the second draw is used.
ANSWER TESTS: The right answer is the exact value from Maxima's integrate, a rational number. AlgEquiv accepts any equivalent form.
FEEDBACK: Swapped limits (`mistake_1`) gets 0.3, with a message that ends in a stray "0". A derivative gets 0. An answer left in u (`mistake_3`) is meant to get 0.5. A worked solution substitutes u = ax − k, changes the limits, integrates and evaluates.
KEYWORDS: substitution with change of limits; power rule for negative exponents; evaluating F(b) - F(a), definite integral, substitution, change of limits, negative power, rational function

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
