GOAL: The student uses a polar double integral to find the area inside r = a + 2 sin θ and outside r = b − sin θ, first finding the angles where the curves meet.
DESCRIPTION: The student is given the two polar curves and a JSXGraph sketch with the region shaded and the angles α, β marked. There are four boxes (algebraic, floats allowed):
- sin θ where the curves meet (from r1 = r2);
- α to 2 dp;
- β = π − α to 2 dp;
- the area ∫ from α to β ∫ from r2 to r1 of r dr dθ, to 2 dp.
STRUCTURE: Four boxes shown together, each with its own tree. β and the area are compared with keys built from the rounded α and β, not from the student's answers.
RANDOMIZATION: `aa` is 4 to 10 and `bb` lies between max(2, aa − 2) and aa − 1, so sin θ = (bb − aa)/3 is −1/3 or −2/3.
ANSWER TESTS:
- sin θ: exact, by AlgEquiv.
- α, β and the area: exact match of the 2 dp values by AlgEquiv, with no tolerance. The area key integrates between the already-rounded α and β.
FEEDBACK:
- −α (the sign dropped) gets 0.5 and a note that sine is negative in the fourth quadrant.
- π + α for β gets 0 and "take π − α".
- The negative of the area (limits swapped) gets 0.5.
- The worked solution goes through the inner and outer integrals.
KEYWORDS: polar coordinates; intersection of polar curves; inverse sine; double integrals in polar form; area element r dr dtheta, double integral, polar coordinates, area, region between curves, intersection angles, arcsin

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
