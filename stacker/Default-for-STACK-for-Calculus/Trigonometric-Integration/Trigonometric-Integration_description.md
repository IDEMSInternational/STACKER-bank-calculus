GOAL: The student finds the indefinite integral of a power of sine, meant to be done with the sine reduction formula.
DESCRIPTION: The student sees the integral of sin^n of a variable (x, y, z or t) and is asked for the antiderivative by the sine reduction formula. One algebraic box takes the answer with its constant c; decimals are not accepted.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: The variable `xx` is one of x, y, z, t and the power `nn` is 2 to 6.
ANSWER TESTS: The Int test in `xx` accepts any correct antiderivative, `ta` = the integral of sin(`xx`)^`nn` + c, up to the constant, in any form.
FEEDBACK: A correct antiderivative without the constant (compared with Maxima's antiderivative) gets 0.5 and a reminder about the constant of integration. Integrating sin^(n-2) instead gets 0 and a message about the wrong power. A node for differentiating instead gets 0 with a message. Penalty 0.1 per wrong try. The worked solution states the reduction formula, applies it for the drawn n, and gives the final antiderivative.
KEYWORDS: indefinite integrals, reduction formula for powers of sine, trigonometric identities, constant of integration, reduction formula, sine power, trigonometric integral, antiderivative, integration of sin^n, constant of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
