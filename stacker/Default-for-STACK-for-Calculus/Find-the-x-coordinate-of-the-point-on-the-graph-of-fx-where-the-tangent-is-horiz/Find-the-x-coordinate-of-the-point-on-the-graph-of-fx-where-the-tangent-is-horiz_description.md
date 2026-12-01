GOAL: The student uses implicit differentiation on the curve x^4 + y^4 + a = b x y^3 to find, to 2 decimal places, the x-coordinate where its tangent is horizontal.
DESCRIPTION: The student sees x^4 + y^4 + a = b·x·y^3 and gives the x-coordinate of "the point" where the tangent is horizontal, to 2 decimal places, in one algebraic box.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `aa` is a whole number from 1 to 8 and `bb` from 2 to 6.
ANSWER TESTS: `ans1` is compared with `ta` = (a/(3 - (4/b)^(4/3)))^(1/4), the positive root, by NumDecPlaces with 2 places. So it needs the right value written with exactly 2 decimal places.
FEEDBACK: No mistake is recognised: a right answer gets 1 and anything else 0, with no message. Each wrong try costs a penalty of 0.1. The worked solution differentiates implicitly and sets y' = 0, which gives y = (4/b)^(1/3)·x. It substitutes back into the curve and solves for x^4, then takes the positive fourth root.
KEYWORDS: implicit differentiation, horizontal tangent where dy/dx is 0, solving for y in terms of x, substitution, roots, rounding, implicit differentiation, horizontal tangent, dy/dx = 0, curve, x-coordinate, quartic

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
