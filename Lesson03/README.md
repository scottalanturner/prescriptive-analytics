# Lesson 3: Optimization Intuition for Managers

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what optimization does, and what it does not do
- Tell feasible plans from infeasible ones
- Decide when an acceptable plan beats the optimal one
- Explain why a single best answer can be risky
- Question a result before you approve it

## The main ideas

| You can now | What we learned |
| --- | --- |
| Explain what optimization does | A systematic search for the best feasible solution |
| Tell feasible from infeasible | Feasible plans satisfy all constraints |
| Choose optimal or acceptable | Ask whether the difference is worth the added complexity |
| Explain the risk of one best answer | It ignores uncertainty, assumptions and tradeoffs |
| Question a result | Does it make sense? What was used up, uncertain or left out? |

## Practice notebooks

This lesson has six practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. What Is Optimization? Your Best Guess Against a Full Search

- Optimization is a systematic search for the best feasible solution.
- It picks from what is possible. It doesn't create new options.
- If every option is poor, the best one is still poor.

[📓 Open in Jupyter](./lesson03_concept01_what_is_optimization.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson03/lesson03_concept01_what_is_optimization.ipynb)

### 2. Feasible and Infeasible: Can You Actually Do It?

- A feasible solution satisfies all constraints. One broken constraint makes a plan infeasible.
- High profit means nothing if you can't carry out the plan.
- "No feasible plan" is useful news. It tells you a constraint has to change.

[📓 Open in Jupyter](./lesson03_concept02_feasible_vs_infeasible.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson03/lesson03_concept02_feasible_vs_infeasible.ipynb)

### 3. Optimal or Acceptable: Is the Difference Worth It?

- Optimal means best for the objective and constraints in the model.
- Acceptable means it meets every constraint and is good enough for your needs.
- When the difference is small, the simpler plan may be the better decision.

[📓 Open in Jupyter](./lesson03_concept03_optimal_vs_acceptable.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson03/lesson03_concept03_optimal_vs_acceptable.ipynb)

### 4. When the Forecast Is Wrong: What the Model Assumes

- A deterministic model treats every input as exact.
- The plan is only as good as the numbers you gave it.
- Ask what happens if the forecast is wrong, and plan again as you learn more.

[📓 Open in Jupyter](./lesson03_concept04_deterministic_limits.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson03/lesson03_concept04_deterministic_limits.ipynb)

### 5. More Than One Good Answer: Plans That Are Almost the Best

- There are often several plans close to the best.
- Close plans can be safer, simpler or easier to explain.
- Ask the model for a few good options, then use judgment to choose.

[📓 Open in Jupyter](./lesson03_concept05_multiple_nearly_optimal_solutions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson03/lesson03_concept05_multiple_nearly_optimal_solutions.ipynb)

### 6. Questioning a Result Before You Approve It

- Ask four questions: does it make sense, what did it use up, what if an input is wrong, and what was left out?
- Look at the limits with nothing left. They are what's holding you back.
- Understanding optimization helps you question a recommendation.

[📓 Open in Jupyter](./lesson03_concept06_interpreting_results.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson03/lesson03_concept06_interpreting_results.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
