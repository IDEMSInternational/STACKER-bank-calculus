GOAL: (the authors' description, for now) This question involves solving equations involving exponentials for the variable \(x\).
Source: calculus/top/Default-for-STACK-for-Calculus/Solving-Exponential-and-Logarithmic-Equations.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - var_1: integer 2..6
- var_2: integer 1..7, not var_1
- var_3: integer 1..7, not var_1, var_2
- const_1: integer 2..9
- const_2: integer 1..7, not var_1, var_2, var_3
- var_5: integer 1..7, not var_1, var_2, var_3, const_2
- const_3: integer 1..7, not var_1, var_2, var_3, const_2, var_5

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer float(rhs(solve(eqn_1,x)[1]))
Part 2: algebraic answer box; counts as right: any equivalent form; right answer float(rhs(solve(eqn_2,x)[1]))
Part 3: algebraic answer box; counts as right: any equivalent form; right answer float((solve(eqn_3,x)[1]))

FEEDBACK: Marking: penalty 0.1
