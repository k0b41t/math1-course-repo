# Lesson 4.10 · Lopsided Data

| | |
|---|---|
| **Unit** | 4 · Descriptive Statistics |
| **Duration** | 2 periods, 50 min |
| **Math I standards** | S-ID.1, S-ID.2, S-ID.3, S-ID.6b |
| **Practices** | MP3, MP4 |
| **AI targets** | [M1-5](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-5--lopsided-data) ([rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-5--lopsided-data)), assessed |
| **AI type** | No-code model trainer (teacher demonstration only); graphing tool or spreadsheet |
| **No-AI alternative** | Students work only from printed data and the demonstration on the projector; no student account is needed |

## Objectives

Students will be able to:

- compare a model's errors for two groups using center and spread (S-ID.2, S-ID.3)
- explain how a model trained on data that leaves out a group makes worse predictions for that group, and say who is affected
- propose what data to add, and predict the effect

## Materials

- [Activity · Lopsided data](activities/lopsided-data.md), printed
- District-approved no-code model trainer on the teacher account (Day 1 demonstration)
- Spreadsheet or graphing tool

## Safeguards

- The demonstration runs on the teacher's account and uses objects, never students' faces or voices.
- The fairness discussion is about how data shapes models. Don't single out any student or group in the class.

## Sequence

**Day 1 — A model that only learned one kind of example**

| Time | Activity |
|---|---|
| 20 min | **Teacher demonstration:** train a two-class image model, "apple" and "not apple," using 20 photos of red apples and 20 photos of other objects. Test it on red apples, then on green and yellow apples. Students record the model's prediction and confidence for each test in a table. |
| 15 min | Retrain with 10 green and yellow apples added. Test again. Students compare the two tables: what changed, and why? |
| 15 min | Activity Part 1: compare the walking-pace model's errors for adults and children. |

**Day 2 — The math of lopsided data**

| Time | Activity |
|---|---|
| 30 min | Activity Parts 2 and 3: center and spread of the errors for each group; who is affected; what data to add; the retrained model. |
| 15 min | Individual exit task (M1-5 evidence): Part 4. |
| 5 min | Close: "Who is missing from the data?" is a question to ask of any AI system. |

## Assessment

**M1-5 (assessed):** activity Parts 2–4, scored with the [rubric](https://ai-ed.omegabluecs.com/rubrics-integrated-math-1/#m1-5--lopsided-data). Proficient: compares groups by center and spread, shows the model's errors are larger for the under-represented group, names who is affected and proposes what data to add.

## Accessibility and print

Describe the demonstration aloud as it runs; post the class prediction table. Activity data prints in black and white.

## Teacher notes

- **Adapting for student training:** if the district provides a no-code model trainer approved for students, pairs can train the "apple" model themselves on school devices, using objects or provided images only. Turn off any setting that saves images to the cloud, and check the tool's age terms.
- The walking-pace data is invented to show the effect clearly. If you add a real-world example, use a published, cited study, and keep the focus on how data shapes results.
