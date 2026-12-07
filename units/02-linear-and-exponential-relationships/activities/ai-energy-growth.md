# Activity · How Fast Is AI's Electricity Use Growing?

| | |
|---|---|
| **Unit / lesson** | 2.9 |
| **Duration** | 2 periods |
| **Math I standards** | F-LE.1a, F-LE.1c, F-LE.2, F-LE.3, F-LE.5 |
| **AI targets** | [M1-3](https://ai-ed.omegabluecs.com/integrated-math-1/#m1-3--linear-or-exponential) |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Context

AI runs in data centers: large buildings full of computers that need electricity to compute and to stay cool. Energy researchers track how much electricity data centers use. Electricity is measured here in **terawatt-hours (TWh)**; one TWh is a billion kilowatt-hours.

## Part 1 · United States, 2014 to 2028

Lawrence Berkeley National Laboratory reports that U.S. data centers used **58 TWh in 2014** and **176 TWh in 2023**, and projects **325 to 580 TWh in 2028**.

Let *t* = years since 2014.

1. Build a **linear** model L(t) through (0, 58) and (9, 176). Round the slope to one decimal place.
2. Build an **exponential** model E(t) = 58 · bᵗ through the same points. Find b to three decimal places.
3. Interpret the slope of L and the growth factor b in context. What percent growth per year does b mean?
4. Use each model to predict 2028 (t = 14).
5. Which prediction falls inside the projected range of 325 to 580 TWh? What does that suggest about how the growth is happening?

## Part 2 · The world, 2024 to 2035

The International Energy Agency estimates that data centers worldwide used about **415 TWh in 2024**, and projects about **945 TWh in 2030** and about **1,200 TWh in 2035**. It describes growth of around **15% per year** from 2024 to 2030.

Let *t* = years since 2024.

6. Write G(t), an exponential model with a starting value of 415 and 15% growth per year.
7. Use G to predict 2030. How close is it to 945 TWh?
8. Use G to predict 2035. Compare with the agency's estimate of 1,200 TWh. Why might the agency expect growth to slow after 2030?
9. Is the change from 2024 to 2030 better described as linear or exponential? Use F-LE.1c in your answer.

## Part 3 · What does it mean?

10. In 3–5 sentences, explain what this growth means for people and the environment. Use at least one number from your models. Include one reason to be careful about the projections, and one question you would want answered before deciding whether the growth is a problem.

## Answer key and look-fors

1. Slope = (176 − 58)/9 ≈ 13.1, so L(t) = 58 + 13.1t.
2. b = (176/58)^(1/9) ≈ 1.131, so E(t) = 58(1.131)ᵗ.
3. L: U.S. data-center use grows by about 13.1 TWh each year. E: it is multiplied by about 1.131 each year, a growth of about 13% per year.
4. L(14) ≈ 241.6 TWh; E(14) ≈ 326 TWh (using b = 1.1313; slightly different with rounding).
5. The exponential prediction is at the low end of the projected range; the linear prediction is below it. The growth is better described by a constant percent rate, and the projections expect it to be at least that fast.
6. G(t) = 415(1.15)ᵗ.
7. G(6) ≈ 960 TWh, close to 945 TWh.
8. G(11) ≈ 1,931 TWh, far above 1,200 TWh. The agency expects growth to slow (for example, because of efficiency gains, power supply limits or slower demand), so a constant 15% rate overestimates the long term.
9. Exponential: 945/415 ≈ 2.28 over 6 years is a constant percent rate of about 14.7% per year, not a constant amount.
10. Look-fors: a correct number from a model, a statement of what it means (more electricity needed, effects on power supply and emissions), a caution (projections are scenarios; data centers serve more than AI), and a genuine question (for example, where the electricity will come from).

## Sources

All last verified 2026-12-06.

- International Energy Agency (2025). *Energy and AI.* IEA, Paris. Licence: CC BY 4.0. https://www.iea.org/reports/energy-and-ai
- Shehabi, A., et al. (2024). *2024 United States Data Center Energy Usage Report.* Lawrence Berkeley National Laboratory, LBNL-2001637. https://eta-publications.lbl.gov/publications/2024-lbnl-data-center-energy-usage-report

## Teacher notes

Accept answers within rounding. If students ask about 2018 to 2023 specifically, the Berkeley Lab report describes growth speeding up in those years as AI servers spread; this is a good prompt for "real data isn't perfectly exponential."
