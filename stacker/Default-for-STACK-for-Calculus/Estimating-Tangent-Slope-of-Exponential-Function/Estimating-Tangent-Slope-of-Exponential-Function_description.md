GOAL: The student finds the slope of the tangent to y = bᵛ at v = 0, given as the limit of a difference quotient, either exactly or to three decimal places.
DESCRIPTION: The text says that the slope of the tangent to y = bᵛ at the point (0, y_cord) is lim (bᵛ − 1)/v, and asks for the slope exactly or correct to three decimal places. There is one algebraic box. The expected answer is ln b.
STRUCTURE: One part.
RANDOMIZATION: `base` is an integer from 2 to 11. The variable `var` is drawn from x, z, w, r, b, q, k, m, n. `y_cord` is an integer from 1 to 4. The point is always 0.
ANSWER TESTS: Node 0 uses AlgEquiv against `ta` = log(`base`), so exact forms like ln(5) count. If that fails, node 1 uses NumDecPlaces with 3, which gives full marks for the value written to exactly three decimal places.
FEEDBACK: No mistake is recognised. Penalty 0.1. The worked solution recalls the definition of the derivative, forms the difference quotient, and applies L'Hôpital's rule to get ln b and its 3-decimal value.
KEYWORDS: derivative as a limit; exponential functions; L'Hopital's rule; natural logarithm, tangent slope, exponential function, difference quotient, limit, derivative at a point, L'Hopital, ln

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
