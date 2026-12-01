GOAL: The student evaluates two logarithms in unusual bases to 6 decimal places with the change-of-base rule.
DESCRIPTION: The student evaluates log_b(n) for a whole number n, and log_d(m/10) for a one-decimal number such as 4.7, each to 6 decimal places. There are two algebraic boxes, and decimals are allowed.
STRUCTURE: Two independent parts on one page, marked by `prt1` and `prt2`.
RANDOMIZATION: `random_num1` (n) is an integer from 10 to 90. `random_num2` (b) is an integer from 2 to 15, not 10. `random_num3` (d) is an integer from 2 to 15, not 10 and not b. `random_num` is an integer from 11 to 99 that is not a multiple of 10 (a loop redraws), so m/10 always has one decimal digit.
ANSWER TESTS: Each box is checked with the decimal-places test at 6 places against ln(n)/ln(b) and ln(m/10)/ln(d), each rounded to 6 decimals. The answer must be written with exactly 6 decimals.
FEEDBACK: No mistakes are recognised: 1 mark or 0 per part. The worked solution rewrites log_b(n) = x as b^x = n, takes ln of both sides, and divides.
KEYWORDS: logarithms and exponentials; change of base formula; natural logarithm; rounding to decimal places, logarithm, change of base, natural log, decimal places, base, numerical evaluation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
