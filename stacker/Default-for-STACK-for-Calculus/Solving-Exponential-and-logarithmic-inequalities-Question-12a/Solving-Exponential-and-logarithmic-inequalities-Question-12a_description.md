GOAL: (the authors' description, for now) This question involves solving equations involving exponential for the variable \(x\).
Source: calculus/top/Default-for-STACK-for-Calculus/Solving-Exponential-and-logarithmic-inequalities-Question-12a.xml (not stated)

DESCRIPTION: One part, with one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Single part

RANDOMIZATION: - rhs_const: integer 8..40 step 2
- lhs_const: rand_with_step(2,20,2)+2
- power: integer 5..9

ANSWER TESTS: algebraic answer box; counts as right: rounded to 2 decimal places; right answer round_dp_n(sol4,2)

FEEDBACK: mistake `rat(ta1)`, scores 0; mistake `rhs(sol3)`, scores 0.75
Marking: penalty 0.1; partial credit for named mistakes
