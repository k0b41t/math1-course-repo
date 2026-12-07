# Activity · Lopsided Data

| | |
|---|---|
| **Unit / lesson** | 4.10 |
| **Duration** | 1–2 periods |
| **Math I standards** | S-ID.1, S-ID.2, S-ID.3, S-ID.6b |
| **AI targets** | [M1-5](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-5--lopsided-data) |
| **AI type** | None for students (teacher demonstration in Lesson 4.10) |
| **No-AI alternative** | Not needed |

## The model

A fitness app predicts a person's walking pace (meters per minute) from their step length (centimeters). Its model was trained on **12 adults** and **no children**. The model it learned is:

**predicted pace ≈ 1.19 × (step length) + 5.1**

The app is now being used by children too. Here is how it did on new users (invented data).

| Group | Step length (cm) | Actual pace (m/min) |
|---|---|---|
| Adult | 67 | 85.2 |
| Adult | 71 | 88.1 |
| Adult | 77 | 97.8 |
| Adult | 80 | 99.5 |
| Child | 40 | 44.6 |
| Child | 44 | 46.9 |
| Child | 48 | 52.1 |
| Child | 52 | 54.4 |
| Child | 56 | 58.7 |

## Part 1 · Predictions and errors

1. Find the predicted pace for each user. Round to one decimal place.
2. Find each residual (actual − predicted).

## Part 2 · Compare the groups

3. Make a dot plot of the residuals with the adults and children shown separately.
4. Find the mean residual and the mean absolute residual (the average size of the error, ignoring sign) for each group.
5. Compare the two groups' errors using center and spread. Which group does the model serve worse? By about how much?

## Part 3 · Why, who and what to do

6. Explain why the errors are larger for children. Use the words "training data."
7. Who is affected, and how? Describe a real consequence for a child using the app.
8. What data should the company add? Predict what will happen to the children's errors.
9. The company retrains with 6 children added. The new model is **predicted pace ≈ 1.54 × (step length) − 21.1**. Its residuals for the test children are 4.2, 0.4, −0.6, −4.4 and −6.2, and for the test adults 3.4, 0.1, 0.6 and −2.3. Compare both groups' mean absolute residuals before and after. What improved, and what got worse?
10. Suggest a better fix than one line for everyone.

## Part 4 · On your own (exit task)

11. A voice assistant was trained mostly on recordings of adults. Explain, using what you learned about errors and groups, what you would expect when children use it, who is affected, and what data you would add.

---

## Answer key and look-fors

1–2. Adults: predicted 84.8, 89.6, 96.7, 100.3; residuals 0.4, −1.5, 1.1, −0.8. Children: predicted 52.7, 57.5, 62.2, 67.0, 71.7; residuals −8.1, −10.6, −10.1, −12.6, −13.0.
4. Adults: mean residual −0.2, mean absolute residual 0.95. Children: mean residual −10.9, mean absolute residual 10.9.
5. The model is much worse for children: it overestimates their pace by about 11 m/min on average, more than 10 times the adults' typical error, and the children's errors are all on one side.
6. The training data had no children, so the model learned the adult pattern only; children's steps relate to pace differently.
7. Sample: the app tells a child they are walking much faster than they are, so its exercise goals and feedback are wrong for children.
8. Add data from children of different ages; their errors should shrink.
9. Children: mean absolute residual falls from about 10.9 to about 3.2. Adults: rises from about 0.95 to about 1.6. One line for both groups improves fairness for children but fits adults a little worse.
10. Sample: a separate model for children, or adding age or height as another input.
11. Look-fors: larger errors for children; who is affected (children who use it, and families); add recordings of children's voices, with consent.

## Teacher notes

Data invented for this activity, designed so the adult-only model is about 1.19x + 5.1 (from 12 adult training points) and the retrained model is about 1.54x − 21.1. Accept answers within rounding.
