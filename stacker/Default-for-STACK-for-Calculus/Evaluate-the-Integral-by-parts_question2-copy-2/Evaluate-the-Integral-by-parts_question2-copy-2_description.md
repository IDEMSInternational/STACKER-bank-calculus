GOAL: The student finds the antiderivative of e^(a x) cos(a x/(a+2)) by integration by parts applied twice, the cyclic case.
DESCRIPTION: The student is asked to evaluate the integral of e^(a x) cos(a x/b) dx, and is reminded of the formula u dv = u v - v du. Five boxes walk through the first application: u, dv, v, the product u v and the remaining integral of v du. A sixth box takes the final antiderivative. The text notes that parts has to be applied a second time. All six boxes are algebraic.
STRUCTURE: One page. Only the final box (`ans1`) is marked, by `prt1`. The five step boxes (`ans1a` to `ans1e`) have no tree, so nothing ever marks them.
RANDOMIZATION: `aa` is an integer from 3 to 6 and `bb` = `aa` + 2, so the integrand is e^(`aa` x) cos(`aa` x/`bb`).
ANSWER TESTS: `ans1`: the model answer `ta` is Maxima's antiderivative plus c (put through trigreduce). It is checked with the Int test in x, so any correct antiderivative with any constant is accepted. The step boxes have the model answer 1 and no test.
FEEDBACK: If the antiderivative is right but has no constant, node 1 gives 0 marks and a reminder to add + c. Node 2 repeats exactly the same check. Its comment says it was meant to catch a derivative given in place of the integral (`sans_2`), but `sans_2` is never used. The worked solution picks u and dv, computes du and v, writes out the first application, sets up the second one and then states the final answer.
KEYWORDS: integration by parts twice; cyclic integrals; integrals of exponentials and cosines, integration by parts, guided steps, e^ax cos, cyclic integral, u and dv, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
