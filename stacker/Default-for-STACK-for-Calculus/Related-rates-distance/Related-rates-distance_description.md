GOAL: The student differentiates the Pythagorean distance with respect to time to find how fast the gap between two cars on perpendicular roads is changing.
DESCRIPTION: The student is told that car A is `dd` km north of a crossing, driving north at `aa` km/h, and car B is `ee` km east, driving east at `bb` km/h. They type how fast the distance between the cars is changing, in km/h, in one algebraic box.
STRUCTURE: A single part, `ans1`, marked by `prt1`.
RANDOMIZATION: `aa` is 50 to 90 in steps of 10. `bb` is 50 to 100 in steps of 10, different from `aa`. `cc` is one of 2 to 6, with `dd` = 3`cc` and `ee` = 4`cc`, so the distance is a whole 5`cc` and the answer, (3`aa` + 4`bb`)/5, is always a whole number.
ANSWER TESTS: (`dd``aa` + `ee``bb`)/sqrt(`dd`^2 + `ee`^2), by algebraic equivalence. Decimals are not allowed, but the answer is always a whole number.
FEEDBACK: The box scores 1 or 0, with no particular mistakes recognised. Penalty 0.1. The worked solution writes D = sqrt(x^2 + y^2), differentiates with the chain rule and fills in the values.
KEYWORDS: related rates; chain rule; Pythagoras; differentiation with respect to time, related rates, distance between cars, perpendicular roads, rate of change, Pythagoras, speed

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
