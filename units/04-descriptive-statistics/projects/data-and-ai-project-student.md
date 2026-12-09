---
title: Data and AI Project
subtitle: Unit 4 project · build a model, then check it
doc_type: Project
meta: [Project, 5 days, On your own, Integrated Math 1]
course: Integrated Math 1
band: 9-12
updated: 2026-12-08
stats: ["3 | data sets to choose from", "1 | model to build", "8 | report sections"]
---

# Data and AI Project

> **Your mission**
>
> Companies build AI models from data. You will build one too: a **linear model** that makes predictions from a data set. Then check it the way a careful engineer would: how big its errors are, whom it might serve badly, and what it can't tell us.
>
> You hand in a **model report** that someone could use to decide whether to trust your model.

## What you'll make

A **model report**, one or two pages or a five-slide presentation, with these eight sections:

1. **The data:** where it came from, what each variable means (with units), and who or what is missing from it.
2. **The model:** a scatter plot, the line of best fit, r, and the slope and intercept explained in context.
3. **The error:** residuals, a residual plot, and a typical error size.
4. **A prediction:** one prediction with an error range, at sensible accuracy, and one prediction you would **not** trust, with the reason.
5. **A fairness check:** split the data by its group column and compare the model's errors for each group, using center and spread. Which group does the model serve worse?
6. **A caution:** one way the model could mislead someone, including correlation and causation.
7. **How it learned:** two or three sentences on how the computer found your line.
8. **AI-use disclosure,** if you used AI to explain a concept.

## Requirements

Every report must have these:

- [ ] **All eight sections** (section 8 only if you used AI).
- [ ] **Units and sensible accuracy** on every number.
- [ ] **Labeled graphs:** every graph has a title and labeled axes.
- [ ] **Your own analysis.** The model, the numbers and the writing are yours.

## Your choices

| You choose | Options |
|---|---|
| Your data set | **[Bike-share rides](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data/bike-share-rides.csv):** ride distance (km) and ride time (min); groups "regular bike" and "e-bike." **[Plant growth](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data/plant-growth.csv):** hours of light per day and growth per week (cm); groups "greenhouse A" and "greenhouse B." **[Phone batteries](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data/phone-batteries.csv):** screen-on time (h) and battery used (%); groups "phone model X" and "phone model Y." |
| Report format | One or two pages, or five slides |
| If you finish early | A published, public data set your teacher approves |

All three data sets are made up and anonymous, and open in any spreadsheet.

## Milestones

| Milestone | Due | What's done by then |
|---|---|---|
| 1 · The data | Day 1 | Data set chosen; variables described; who or what is missing (section 1) |
| 2 · The model | Day 2 | Scatter plot, line, r, slope and intercept (section 2) |
| 3 · Error and prediction | Day 3 | Residuals and prediction with error range, plus one prediction you wouldn't trust (sections 3–4) |
| 4 · Fairness and caution | Day 4 | Fairness check, caution and how it learned (sections 5–7) |
| 5 · Final report | Day 5 | Report finished; short gallery walk |

> **AI use**
>
> This project needs no AI. You may use your district-provisioned chat assistant only to explain a concept you're stuck on, such as what a residual means. AI may not do the analysis or write any part of the report. Disclose any use with the class [AI-use disclosure](https://github.com/k0b41t/math1-course-repo/blob/main/units/01-relationships-between-quantities/handouts/ai-use-disclosure.md).

## Questions to plan with

1. What does one row of your data set describe, and who or what is not in it?
2. Does a straight line fit your scatter plot well? How can you tell?
3. Where does your model make its biggest errors?
4. Would you trust a prediction far outside your data? Why or why not?
5. If one group in the data is small, what might that mean for the model's errors for that group?

## Toolbox

| Tool | What it's for |
|---|---|
| A spreadsheet's scatter chart and trendline | Your plot and line of best fit |
| `SLOPE`, `INTERCEPT` and `CORREL` | The line's numbers and r |
| A residual column: actual minus predicted | Your errors and residual plot |
| `AVERAGE`, `MEDIAN` and `STDEV` with a filter by group | Comparing errors for each group |
| Your notes from Lessons 4.5 to 4.10 | Fitting, residuals, correlation and lopsided data |

> **Heads up**
>
> Use only the class data sets or a public data set your teacher approves. Never collect or use data about people in our class.

## Turn in

- [ ] Your model report, with all its sections.
- [ ] Your spreadsheet.
- [ ] Your AI-use disclosure, if you used AI.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. Would you let a company use your model to make decisions? For whom, and when not?
2. What did the fairness check show, and what data would you add to fix it?
3. How is the way your computer found the line like the way an AI model learns?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Model and error | A prediction from a graph, with no model or no mention of error | A line and a prediction, but slope, intercept, residuals or r misread, or correlation treated as causation | A linear model with slope and intercept explained in context with units; error described with residuals and r; correlation is not causation | Compares two models for the same data using residuals and says which one an AI system should use |
| How it learned | Treats the line as a given formula, or says AI "knows" the answer | Says the line came from data, but can't explain what "best" fit means | Explains learning as reducing error, and how the fit changes when data is added | Predicts how a new data point will move the line, tests it and explains the result |
| Fairness check | No difference between groups found | A difference noticed, not connected to the data | Groups compared by center and spread; shows which group gets larger errors, who is affected, and what data to add | Predicts how the added data would change the errors, and checks it |
| Report quality | Sections missing | Most sections; units or labels missing | All sections, with units, sensible accuracy and labeled graphs | Clear enough for someone to decide whether to trust the model |

Credits: the three data sets were made up for this course and are shared under the MIT License. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
