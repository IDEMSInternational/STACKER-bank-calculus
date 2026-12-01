GOAL: The student fits Newton's law of cooling to one reading and finds when coffee first reaches, and then drops below, the serving range, to the nearest half minute.
DESCRIPTION: Coffee should be served between A and A+20 °F. It is poured at A+45 °F and, after d minutes in a room at R °F, has cooled to A+25 °F. The student gives two times in minutes, rounded to the nearest half minute: when the coffee is first cool enough to serve (it reaches A+20), and when it is too cold (it reaches A). Each goes in an algebraic box, and decimals are allowed.
STRUCTURE: There are two parts, shown together, each with its own tree (`prt1`, `prt2`). Each is marked on its own.
RANDOMIZATION: `aa` is drawn from 110 to 160 in steps of 5, `dd` from 2 to 6, and the room temperature `ee` from 50 to 90 in steps of 10. The other temperatures follow from `aa`.
ANSWER TESTS: Each time is t = d ln((T - R)/(T0 - R))/ln((T1 - R)/(T0 - R)). This is rounded to 2 decimal places and then to the nearest half minute (`ta1`, `ta2`), and any equivalent value counts.
FEEDBACK: A time correct to 1 decimal place instead of the nearest half minute gets 0.5, with a message saying so. Other answers get 0. The worked solution solves for the cooling constant, writes the model, and solves for each time. The penalty is 0.1 a try.
KEYWORDS: Newton's law of cooling; exponential decay; natural logarithms; solving exponential equations; rounding, Newton's law of cooling, exponential model, coffee temperature, logarithm, cooling constant, modelling

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
