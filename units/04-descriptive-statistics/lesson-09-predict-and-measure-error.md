# Lesson 4.9 · Predict and Measure Error

| | |
|---|---|
| **Unit** | 4 · Descriptive Statistics |
| **Duration** | 2 periods, 50 min |
| **Math I standards** | S-ID.6a, S-ID.6b, S-ID.6c, S-ID.7, S-ID.8, S-ID.9; N-Q.3 |
| **Practices** | MP4, MP6 |
| **AI targets** | [M1-2](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-2--predict-and-measure-error) ([rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-2--predict-and-measure-error)), assessed; [M1-1](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-1--a-model-is-a-pattern) revisited |
| **AI type** | None (graphing tool or spreadsheet) |
| **No-AI alternative** | Not needed (no AI is used) |

## Objectives

Students will be able to:

- fit a linear model, interpret its slope and intercept, and describe its error with residuals and r
- make a prediction with a stated error range, at a sensible level of accuracy (N-Q.3)
- explain one way the prediction could mislead, including extrapolation and correlation vs. causation
- explain, in their own words, how this model "learned" from data (M1-1)

## Materials

- Spreadsheet or graphing tool; battery data below; M1-2 task sheet (the problems below)

## Sequence

**Day 1 — Build the model**

| Time | Activity |
|---|---|
| 10 min | Warm-up: "A phone says '4 hours of battery left.' How do you think it knows? How sure is it?" |
| 30 min | Problems 1–5 in pairs. |
| 10 min | Debrief: phones and apps make predictions like this all the time, with a model learned from data. |

**Day 2 — Predictions with error, individually (M1-2 evidence)**

| Time | Activity |
|---|---|
| 35 min | Problems 6–9, individually. |
| 15 min | Share: compare error ranges; discuss which predictions are trustworthy. |

## The battery data

A phone tester records how much battery is used for different amounts of screen-on time (invented data).

| Screen-on time (hours) | 0.5 | 1.0 | 1.5 | 2.0 | 2.5 | 3.0 | 3.5 | 4.0 | 4.5 | 5.0 | 5.5 | 6.0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Battery used (%) | 9 | 16 | 20 | 28 | 30 | 38 | 41 | 50 | 52 | 61 | 62 | 71 |

## Practice problems

1. Make a scatter plot and describe the relationship.
2. Use technology to find the line of best fit and r.
3. Interpret the slope and intercept in context.
4. Find the residuals and make a residual plot. Is a linear model reasonable?
5. In your own words: how did the computer "learn" this line? (M1-1)
6. Predict the battery used after 4.2 hours of screen time. Give an error range based on the residuals, rounded sensibly.
7. Predict when the battery would reach 100% used. Should you trust this prediction as much as the one in problem 6? Explain.
8. A student claims, "Using the screen causes battery drain, and this data proves it." What can this data show, and what can't it show?
9. Describe one way an app using this model could mislead a user.

**Answer key:** 2. ŷ ≈ 10.95x + 4.2; r ≈ 0.997 · 3. Each extra hour of screen time uses about 11% of the battery; about 4% is used with no screen time (background use) · 4. Residuals scatter between about −2.5 and +2, with no pattern; a linear model is reasonable · 5. It tried lines and kept the one that makes the (squared) errors smallest · 6. About 50%, give or take about 2.5 percentage points (roughly 48% to 53%) · 7. About 8.7 hours; less trustworthy, because it is beyond the data (extrapolation) · 8. It shows a strong association; it doesn't by itself prove the cause (though here the cause is plausible); other factors, like brightness or apps used, could matter · 9. Samples: it ignores brightness or apps; it was tested on one phone; it reports one number with no error range.

## Assessment

**M1-2 (assessed):** problems 6–9, scored with the [rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-2--predict-and-measure-error). Proficient: fits the model, interprets slope and intercept with units, describes error with residuals and r, gives a prediction with an error range and explains why correlation doesn't prove causation. Problem 5 is additional M1-1 evidence.

## Accessibility and print

Data and task sheet print in black and white; spreadsheet steps written out.

## Teacher notes

Students apply the same steps to a data set of their choice in the Data and AI project (Lesson 4.11).
