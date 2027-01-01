# Lesson 11: AI-Enhanced Prescriptive Analytics and Simulation

## Learning Objectives

By the end of this lesson, you will be able to:

- Use simulation to see how often a plan works
- Find the best plan first, and then test it
- Use a prediction without hiding how wrong it could be
- Check the work of an AI tool before you trust it
- Find the values and the bias inside a model

## The main ideas

| You can now | What we learned |
| --- | --- |
| See how often a plan works | Try it on thousands of days, with everything changing at once |
| Find the plan, then test it | Optimize first, simulate second, and watch for linked risks |
| Use a prediction safely | Pass along how far off it could be |
| Check an AI tool | Compare each sentence with the model and the data |
| Find values and bias | Look at the objective, the constraints and the data |

## Practice notebooks

This lesson has six practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. Play the Same Day 10,000 Times

- Simulation tests one decision on thousands of made-up days.
- A plan that works on average can fail half of the time.
- It tells you how often, and how badly. You decide what's acceptable.

[📓 Open in Jupyter](./lesson11_concept01_monte_carlo_simulation.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson11/lesson11_concept01_monte_carlo_simulation.ipynb)

### 2. Find the Best Plan, Then Test It

- Optimize first to find a plan. Then simulate to see how it holds up.
- The promised result is often the best case.
- Compare a few plans on the same made-up days.

[📓 Open in Jupyter](./lesson11_concept02_optimize_then_simulate.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson11/lesson11_concept02_optimize_then_simulate.ipynb)

### 3. When a Prediction Becomes a Plan

- Machine learning makes predictions. They become inputs to the optimization model.
- Pass along the uncertainty, not just the number.
- If the prediction is wrong, the plan is wrong too.

[📓 Open in Jupyter](./lesson11_concept03_ml_prescriptive_workflows.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson11/lesson11_concept03_ml_prescriptive_workflows.ipynb)

### 4. Check the AI's Work

- AI speeds up the first draft. Every answer still needs a person to check it.
- Sounding confident isn't the same as being right.
- Check what it says against the model and the data, one sentence at a time.

[📓 Open in Jupyter](./lesson11_concept04_genai_modeling_partner.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson11/lesson11_concept04_genai_modeling_partner.ipynb)

### 5. How Bias Gets Into a Model

- A model trained on unfair history learns to be unfair.
- An optimizer can make a small bias much bigger.
- Every model has someone's values in it: the objective, the constraints and the data. Examine them.

[📓 Open in Jupyter](./lesson11_concept05_ethical_considerations.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson11/lesson11_concept05_ethical_considerations.ipynb)

### 6. When Bad Things Happen Together

- Ask whether the bad things could happen at the same time.
- Treating linked risks as separate makes real risk look smaller.
- An average won't show you the problem.

[📓 Open in Jupyter](./lesson11_concept06_linked_risks.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson11/lesson11_concept06_linked_risks.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
