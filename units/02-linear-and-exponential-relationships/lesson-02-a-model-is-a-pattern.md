# Lesson 2.2 · A Model Is a Pattern

| | |
|---|---|
| **Unit** | 2 · Linear and Exponential Relationships |
| **Duration** | 2 periods, 50 min |
| **Math I standards** | F-IF.1, F-IF.2, F-BF.1a; previews S-ID.6 |
| **Practices** | MP4 |
| **AI targets** | [M1-1](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-1--a-model-is-a-pattern) ([rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-1--a-model-is-a-pattern)) |
| **AI type** | Graphing tool (teacher and students); no-code model trainer (teacher demonstration only) |
| **No-AI alternative** | Students use the printed data and paper graphs; the model-trainer demonstration is shown on the projector, so no student account is needed |

## Objectives

Students will be able to:

- compare a function given by a rule with a function fit to data (F-IF.1, F-BF.1a)
- explain that a computer "learns" a model by finding the pattern that makes its errors smallest
- describe how a fitted model changes when a new data point is added

## Materials

- Graphing tool on the projector; student graphing tool or graph paper
- "Two functions" data sheet (below)
- District-approved no-code model trainer on the teacher account (Day 2 demonstration)

## Safeguards

- The model-trainer demonstration runs on the teacher's account. Students do not sign in to it.
- Use objects or drawings for the demonstration, never students' faces or voices.

## Sequence

**Day 1 — A rule vs. a pattern**

| Time | Activity |
|---|---|
| 5 min | Warm-up: "A phone plan charges $20 plus $5 per GB. A different company won't share its formula, but you have a list of past bills. How could you predict next month's bill?" |
| 15 min | **Function A (a rule):** C(g) = 20 + 5g. Students make a table and graph. **Function B (from data):** the table below of hours of sleep and reaction-time scores. Students plot the points. Is there a formula? Can we still predict? |
| 20 min | Teacher demonstration in the graphing tool: draw a line by eye through Function B's data, then measure each point's vertical miss (error). Try three different lines. Students record the total of the absolute errors for each. Then the tool's line of best fit: the computer tried lines until the errors were as small as possible. |
| 10 min | Debrief: "The rule came from a person. The line of best fit came from the data. That's the basic idea behind machine learning: a computer finds the pattern that makes its errors smallest." Exit: M1-1 check (below), question 1. |

**Day 2 — Adding data, and a model that learns from examples**

| Time | Activity |
|---|---|
| 10 min | Warm-up: predict how the line of best fit moves if we add the point (4, 330). |
| 10 min | Teacher adds the point in the graphing tool; the line shifts. Discuss: new data changes what the model "learned." |
| 20 min | **Teacher demonstration with a no-code model trainer:** train an image classifier with two classes (for example, "pencil" and "eraser"), 15 examples each, held up to the camera. Test it. Then add five photos of a red pencil and test again. Students record each prediction and its confidence, and answer: what did the model learn from? What changed when we added examples? |
| 10 min | Exit: M1-1 check, questions 2–3. |

## "Two functions" data (Function B)

| Hours of sleep (x) | 5 | 5.5 | 6 | 6.5 | 7 | 7.5 | 8 | 8.5 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Reaction time score (y), ms | 340 | 332 | 318 | 315 | 301 | 298 | 290 | 284 | 281 |

*Data invented for this lesson.*

## M1-1 check

1. Which function came from a rule and which came from data? How do you know?
2. What does it mean for a computer to "learn" a line of best fit?
3. When the point (4, 330) was added, did the line get steeper, flatter or stay the same? Why?

**Look-fors (Proficient):** names the rule (C) and the data-fit (B); explains learning as trying lines and keeping the one with the smallest total error; says the line got flatter because the new point sits below where the old line predicted (the old line predicts about 352 ms at x = 4), which pulls the left end down.

## Assessment

M1-1 is scored from the check above with the [rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-1--a-model-is-a-pattern), and again in Unit 4 when students fit models themselves.

## Accessibility and print

Data sheet and graphs print in black and white. Describe the demonstration aloud as it runs; post the class's recorded predictions so all students can see them.

## Teacher notes

- Line of best fit: the graphing tool's linear regression minimizes squared errors; for students, "smallest total error" is enough now. Residuals are formal in Unit 4 (S-ID.6b).
- Check: with the original nine points the regression line is about y = −15.1x + 412; it predicts about 352 ms at x = 4. Adding (4, 330) makes the line flatter (y ≈ −12.5x + 393).
- **Adapting for student training:** if the district provides a no-code model trainer approved for students, pairs can train the two-class model themselves on a school device, using objects only. Keep the same recording sheet. Check the tool's age terms and turn off any setting that saves images to the cloud.
