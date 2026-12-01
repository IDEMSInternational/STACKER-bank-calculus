GOAL: (the authors' description, for now) Interpreting the derivative as a limit involves understanding how, mathematically, the derivative of a function \( f(x) \) at a point \( x = a \) is defined as \( f'(a) = \lim_{{h \to 0}} \frac{{f(a + h) - f(a)}}{h} \), capturing the instantaneous rate of change as the change in \( x \) (represented by \( h \)) approaches zero.
Source: calculus/top/Default-for-STACK-for-Calculus/Interpreting-the-derivative-as-a-limit.xml (not stated)

DESCRIPTION: One part, with one radio box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Single part

RANDOMIZATION: - func_coeff: integer 3..10
- func_power: integer 2..6
- lim_point: integer 2..5
- incorr_ans: rand_selection([ [2, false, sconcat("\\(\\displaystyle \\lim_{h \\rightarrow 0} \\frac{", func_coeff, (lim_point + h)^func_power, "-", func_coeff, x^func_power, "}{h} \\)")], [3, false, sconcat("\\(\\displaystyle \\lim_{h \\rightarrow 0} \\frac{", func_coeff, (x + h)^func_power, "-", func_coeff*lim_point^func_power, "}{h} \\)")], [4, false, sconcat("\\(\\displaystyle \\lim_{h \\rightarrow 0} \\frac{", func_coeff, (x + h)^func_power, "-", func_coeff, x^func_power, "}{h} \\)")], [5, false, sconcat("\\(\\displaystyle \\lim_{h \\rightarrow 0} \\frac{", func_coeff, "(", lim_point + h^func_power, ")", "-", func_coeff*lim_point^func_power, "}{h} \\)")], [6, false, sconcat("\\(\\displaystyle \\lim_{h \\rightarrow", lim_point, "} \\frac{", func_coeff, (lim_point + h)^func_power, "-", func_coeff*lim_point^func_power, "}{h} \\)")] ], 3)
- ma: random_permutation(append([corr_ans], incorr_ans))

ANSWER TESTS: radio answer box; counts as right: the right option

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
