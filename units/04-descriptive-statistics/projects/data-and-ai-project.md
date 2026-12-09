# Project · Data and AI: Build a Model, Then Check It

| | |
|---|---|
| **Unit** | 4 |
| **Duration** | 5 days |
| **Math I standards / practices** | S-ID.1, S-ID.2, S-ID.3, S-ID.6a–c, S-ID.7, S-ID.8, S-ID.9; N-Q.1–3; MP3, MP4, MP6 |
| **AI targets** | [M1-2](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-2--predict-and-measure-error) ([rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-2--predict-and-measure-error)), [M1-1](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-1--a-model-is-a-pattern), [M1-5](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-5--lopsided-data) |
| **AI type** | None required. A district-provisioned chat assistant may be used only to explain a concept, under the math class AI rule, and must be disclosed. |
| **No-AI alternative** | The project needs no AI |

**Student version:** [Data and AI Project student project (PDF)](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data-and-ai-project-student.pdf), with fillable reflection boxes; the same project as a [web page](data-and-ai-project-student.md). Give it to each student. It states the mission, the report sections, the requirements, the choices, the milestones, AI use and the scoring, and leaves the spreadsheet steps to the student. The rest of this page is the teacher version, with the supports and what the fairness check should find. To change the student version, edit the `-student.md` file and regenerate the PDF with the AI Education guide's `resources/brand/documents/tools/md2pdf.py`.

## The task (student-facing)

Companies build AI models from data. You will build one too: a linear model that makes predictions from a data set. Then you will check it the way a careful engineer would: how big its errors are, whom it might serve badly, and what it can't tell us.

Choose one data set from the class data library (below). Do not collect data about people in our class.

You will turn in a **model report** (one or two pages, or a five-slide presentation) with:

1. **The data:** where it came from, what each variable means (with units), and who or what is missing from it.
2. **The model:** scatter plot, line of best fit, r, and the slope and intercept interpreted in context.
3. **The error:** residuals, a residual plot, and a typical error size.
4. **A prediction:** one prediction with an error range, at sensible accuracy, plus one prediction you would **not** trust, and why.
5. **A fairness check:** split the data into two groups (the data sets include a group column) and compare the model's errors for each group using center and spread. Which group does it serve worse?
6. **A caution:** one way the model could mislead someone, including correlation vs. causation.
7. **How it learned:** two or three sentences explaining how the computer found your line.
8. **AI-use disclosure** (if you used AI to explain a concept).

## Class data library

Three invented, anonymous data sets, as CSV files that open in any spreadsheet. Each has a group column for the fairness check, and in each one the smaller group behaves a little differently:

- [Bike-share rides](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data/bike-share-rides.csv): ride distance (km) and ride time (min); groups "regular bike" (24 rides) and "e-bike" (8 rides).
- [Plant growth](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data/plant-growth.csv): hours of light per day and growth per week (cm); groups "greenhouse A" (20 plants) and "greenhouse B" (10 plants).
- [Phone batteries](https://github.com/k0b41t/math1-course-repo/blob/main/units/04-descriptive-statistics/projects/data/phone-batteries.csv): screen-on time (h) and battery used (%); groups "phone model X" (22 tests) and "phone model Y" (8 tests).

Students who finish early may use a published, public data set the teacher approves.

## Milestones

| Day | Milestone | Check |
|---|---|---|
| 1 | Choose a data set; describe the variables and who or what is missing | Teacher check of section 1 |
| 2 | Scatter plot, model, r, slope and intercept | Section 2 draft |
| 3 | Residuals, prediction with error range, untrustworthy prediction | Sections 3–4 draft |
| 4 | Fairness check by group; caution; how it learned | Sections 5–7 draft |
| 5 | Finish report; short gallery walk | Final report |

## Requirements

- Every number has units and sensible accuracy (N-Q.3).
- Every graph has labeled axes and a title.
- Any AI use is disclosed with the class [AI-use disclosure](../../01-relationships-between-quantities/handouts/ai-use-disclosure.md).

## Safeguards

- Data sets are invented and anonymous. No student collects or uses data about classmates.
- AI may explain concepts only; it may not do the analysis or write the report.

## Scoring

- **Math (project checklist):** sections 1–4 and 6, scored for accuracy and interpretation.
- **AI targets:** M1-2 from sections 2–4 and 6; M1-1 from section 7; M1-5 from section 5. Use the [rubrics](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/).

## Supports and extensions

- **Supports:** a report template with sentence frames; spreadsheet steps on a card; partner work for days 1–2.
- **Extensions:** compare a linear model with an exponential one for the same data; write a short "model card" explaining when the model should not be used.

## Teacher notes

- The three data sets are in `projects/data/`. In each, the smaller group follows a different pattern (e-bikes are faster per km; greenhouse B grows less per hour of light; phone model Y drains faster), so a single model fit to all the data serves the smaller group worse, and the fairness check finds something real.
- The project replaces most of the Unit 4 practice in its final week; give the Unit 4 assessment after it.
