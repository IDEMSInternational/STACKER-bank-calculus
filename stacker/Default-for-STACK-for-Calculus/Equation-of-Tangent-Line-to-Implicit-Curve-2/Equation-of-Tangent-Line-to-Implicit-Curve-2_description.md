GOAL: The student finds the tangent line to a curve a·xᵐ + b·yⁿ = k at a given point by implicit differentiation, in four guided steps.
DESCRIPTION: The curve is a·xᵐ + b·yⁿ = k and the point is (x0, y0). Step 1 (`ans4`): the implicitly differentiated equation, typed with diff(y,x). Step 2 (`ans1`): y' found from Step 1. Step 3 (`ans2`): the slope at the point. Step 4 (`ans3`): the tangent line equation. All four boxes are algebraic with floats forbidden.
STRUCTURE: The four steps are shown together, each with its own tree and marked against its own key. `prt2` and `prt3` look at an earlier box in a mistake node.
RANDOMIZATION: `coef_x` and `coef_y` are integers from 1 to 5. Both exponents are drawn from 2 to 4 inside `func_x` and `func_y`. `lhs_question_func` is from 2 to 5 and `x_point` from 2 to 5. `y_point` is −√s with s from 2 to 5. The point is not made to lie on the curve.
ANSWER TESTS: All AlgEquiv. `ans4` against `ta4`, `ans1` against −f_x/f_y, `ans2` against its value at the point, and `ans3` against y = `ta2`·(x − x0) + y0.
FEEDBACK: The nodes are the same as in the first version: the derivative without the dy/dx factor gets 0.5 (`prt4`); solving for y instead of y' gets 0 (`prt1`); swapped coordinates get 0 but the node tests `ans1` (`prt2`); a line from the student's own slope gets 0.3 against `mistake1b` (`prt3`). Penalty 0.1. The worked solution is short: it lists each step's answer and the expanded line.
KEYWORDS: implicit differentiation; chain rule; slope of a tangent; point-slope form of a line, implicit differentiation, tangent line, dy/dx, slope at a point, chain rule, implicit curve

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
