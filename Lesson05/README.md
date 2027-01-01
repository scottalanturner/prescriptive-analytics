# Lesson 5: Sensitivity, Validation, and the Manager's Smell Test

## Learning Objectives

By the end of this lesson, you will be able to:

- Test how sensitive a recommendation is to its inputs
- Use what-if analysis to plan for more than one future
- Find the point where a model breaks
- Tell a fragile decision from a robust one
- Decide when to trust, question or reject a recommendation

## The main ideas

| You can now | What we learned |
| --- | --- |
| Test sensitivity | Change an input a little. Does the recommendation change a lot? |
| Use what-if analysis | Explore a bad, a normal and a good future |
| Find where a model breaks | Test the lowest and highest values that could happen |
| Tell fragile from robust | Fragile needs everything to go right. Robust does not |
| Trust, question or reject | Use the smell test: does it make practical sense? |

## Practice notebooks

This lesson has seven practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. Sensitivity Analysis: Change an Input, Watch the Answer

- Sensitivity analysis shows how the recommendation changes when an input changes.
- Steep means a small error matters. Flat means it doesn't.
- Test before you act, so you know whether the recommendation is fragile.

[📓 Open in Jupyter](./lesson05_concept01_sensitivity_analysis.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept01_sensitivity_analysis.ipynb)

### 2. What-If Analysis: Plan for More Than One Future

- Test at least three futures: a bad one, a normal one and a good one.
- Look at the worst case, and ask whether you could live with it.
- The goal is to be ready. You don't have to guess which future will happen.

[📓 Open in Jupyter](./lesson05_concept02_what_if_analysis.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept02_what_if_analysis.ipynb)

### 3. Extreme-Value Testing: Where Does It Break?

- Test the lowest and highest values that could really happen.
- Write down the range where the model can be trusted.
- Decide now what you'll do outside that range.

[📓 Open in Jupyter](./lesson05_concept03_extreme_value_testing.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept03_extreme_value_testing.ipynb)

### 4. Fragile or Robust? The Concert and the Rain

- A fragile plan does great when you're right and badly when you're wrong.
- A robust plan gives up a little to avoid a disaster.
- Ask how bad the bad day is, as well as how good the average is.

[📓 Open in Jupyter](./lesson05_concept04_fragile_vs_robust_decisions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept04_fragile_vs_robust_decisions.ipynb)

### 5. Stress Testing: Break the Assumptions on Purpose

- List your assumptions, including the ones nobody said out loud.
- Break them one at a time, then together.
- You don't have to survive everything. You do need to know what you can't survive.

[📓 Open in Jupyter](./lesson05_concept05_assumption_stress_testing.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept05_assumption_stress_testing.ipynb)

### 6. The Smell Test: Does This Make Sense?

- A sanity check asks whether a recommendation makes practical sense.
- An answer can be right in math and wrong for the business.
- A strange answer often means a constraint is missing.

[📓 Open in Jupyter](./lesson05_concept06_sanity_checks.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept06_sanity_checks.ipynb)

### 7. Trust, Question or Reject: All the Tests Together

- The tests tell you when to trust, question or reject a recommendation.
- A plan that changes when conditions change is doing its job.
- Approve the plan, and say what it can't handle.

[📓 Open in Jupyter](./lesson05_concept07_comprehensive_validation_workflow.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson05/lesson05_concept07_comprehensive_validation_workflow.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
