GOAL: The student works through two rounds of integration by parts on e^(ax)·cos(cx), filling in each intermediate piece, and then gives the antiderivative.
DESCRIPTION: For ∫ e^(a·x)·cos(a·x/b) dx the student fills in, in order:
- u and dv (`ans1a`, `ans1b`);
- du/dx and v (`ans1c`, `ans1d`);
- the two pieces of the parts formula, uv and v·du/dx (`ans2a`, `ans2b`);
- for the second round, s, dt/dx, ds and t (`ans3a` to `ans3d`);
- the two pieces of that formula (`ans4a`, `ans4b`);
- the final antiderivative (`ans1`).
All 13 boxes are algebraic.
STRUCTURE: All the boxes are shown together, grouped into steps. u, dv, du/dx and v each have their own tree. `prt2`, `prt3` and `prt4` are meant to check a group of boxes each, and `prt1` checks the final answer.
RANDOMIZATION: `aa` is an integer from 3 to 6 and `bb` = `aa` + 2.
ANSWER TESTS: The final answer uses the Int test against `ta`, so any antiderivative with a constant counts. The other boxes use AlgEquiv against their keys: u = e^(ax), dv = cos(ax/b), du/dx = a·e^(ax), v = (b/a)·sin(ax/b), uv, v·du/dx, s = a·e^(ax), dt/dx = v, ds = a²·e^(ax), t = ∫v dx, s·t (`ta4a`) and t·ds.
FEEDBACK: Beyond right or wrong, there is only a missing-constant message on the final answer. Its key `sans_1` is not defined in this question. Penalty 0.1. The worked solution goes through the same steps and ends with the antiderivative.
KEYWORDS: integration by parts; derivatives and integrals of exponentials and cosines; cyclic integrals, integration by parts, guided steps, e^ax cos, cyclic integral, u and dv, mastery quiz

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
