GOAL: The student finds dy/dx by implicit differentiation in two steps: first the differentiated equation, then dy/dx on its own.
DESCRIPTION: The student is given a·y^p + c·x^q = e·x^r. Step 1 shows "( box ) · dy/dx + box": the first box takes the coefficient of dy/dx and the second takes the rest of the differentiated equation as an equation (hint "? = ?"). Step 2 asks for dy/dx in an algebraic box.
STRUCTURE: Three boxes in two steps shown together. `prt1` marks only the first box; `prt2` marks dy/dx. The second box of step 1 (`ans1s`) is not marked by any tree.
RANDOMIZATION: `aa` and `cc` are nonzero integers from -7 to 7, `ee` from -5 to 5 (not 0); `bb` and `gg` from 1 to 5 and `dd` from 1 to 9.
ANSWER TESTS: Coefficient a·p·y^(p-1), any equivalent form; the rest of the equation c q x^(q-1) = e r x^(r-1) (never checked); dy/dx = (e r x^(r-1) - c q x^(q-1))/(a p y^(p-1)), any equivalent form.
FEEDBACK: `prt1` has two mistake nodes for differentiating with respect to y, and `prt2` one for an added constant, all scoring 0. The worked solution is the same as in the one-step version, with the rules table.
KEYWORDS: implicit differentiation; chain rule; power rule; solving a linear equation for dy/dx, implicit differentiation, dy/dx, chain rule, power rule, step by step, equation in x and y

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
