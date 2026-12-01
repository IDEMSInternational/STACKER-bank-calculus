GOAL: Differentiate a curve implicitly, solve for y', evaluate the slope at a point and write the tangent line.
DESCRIPTION: The student is given a·x^p + b·y^q = k and a point (x0, y0), then goes through four steps: (1) type the differentiated equation, using diff(y,x) for y'; (2) type y' as a formula in x and y; (3) type the slope m at the point; (4) type the tangent line as an equation. That makes four algebraic boxes (`ans4`, `ans1`, `ans2`, `ans3`, in that order on screen).
STRUCTURE: Four steps shown together, one tree per box. Every box is marked against the teacher's value. The tangent-line tree is meant to follow through from the student's slope, but that check never fires (see below).
RANDOMIZATION: `coef_x` and `coef_y` are integers from 1 to 5, and the powers of x and y are each 2, 3 or 4. `lhs_question_func` is an integer from 2 to 5, `x_point` from 2 to 5, and `y_point` is -sqrt(k) for k from 2 to 5.
ANSWER TESTS: All AlgEquiv. Step 1: `diff_func1` + `diff_func2`·dy/dx = 0. Step 2: -`diff_func1`/`diff_func2`. Step 3: that ratio at the point. Step 4: y = m(x - x0) + y0.
FEEDBACK: Step 1: leaving out the dy/dx factor gets 0.5, with a message that shows the missing term. Step 2: making y the subject instead of y' gets 0 with a message. Step 3: swapping x and y when substituting is meant to get 0 with a message. Step 4: a line built from the student's own wrong slope is meant to get 0.3. The worked solution gives each step's result.
KEYWORDS: implicit differentiation; chain rule with y depending on x; slope of a tangent; point-slope form of a line, implicit differentiation, tangent line, slope, gradient, dy/dx, point-slope form, curve

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
