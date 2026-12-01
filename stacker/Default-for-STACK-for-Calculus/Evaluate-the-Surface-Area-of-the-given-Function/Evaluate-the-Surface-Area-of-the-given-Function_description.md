GOAL: The student finds, to 2 decimal places, the area of the surface made by rotating a piece of the parabola y = c + k x^2 about the y-axis.
DESCRIPTION: The student finds the area of the surface obtained by rotating y = c + k x^2, for p ≤ x ≤ q, about the y-axis, rounded to 2 decimal places. There is one algebraic box, and decimals are allowed.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `const` and `coeff_x_squared` are integers from 1 to 5. `lower_limit` is an integer from 0 to 3, and `higher_limit` is `lower_limit` plus 1 to 4.
ANSWER TESTS: The model answer `ta` is the integral of 2 pi x sqrt(1 + (2kx)^2) dx, rounded to 2 decimals. It is compared with AlgEquiv, so only a value that matches the 2-decimal number is accepted.
FEEDBACK: Node 1 (differentiated instead of integrating) gives 0 marks, and node 2 (a constant of integration added) gives 0.5 marks. Neither can match in practice (see the notes). The worked solution forms ds, sets up the integral of 2 pi x ds, gives the antiderivative, the exact value and the rounded value.
KEYWORDS: derivative of a polynomial; arc length element ds; surface area of revolution about the y-axis; definite integration by substitution; rounding to decimal places, surface area, solid of revolution, rotation about y-axis, parabola, arc length, definite integral, decimal answer

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
