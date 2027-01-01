# Lesson 4: Linear Optimization Fundamentals and Parameter Risk

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what makes a model linear
- Treat parameters as settings, and ask where they came from
- Explain how a forecast error spreads through a plan
- Show how an average can hide a problem
- Check data, and write down your assumptions

## The main ideas

| You can now | What we learned |
| --- | --- |
| Explain what makes a model linear | Relationships are proportional and additive: straight lines |
| Treat parameters as settings | Wrong inputs lead to wrong recommendations. Ask for the source |
| Follow a forecast error | It spreads to every decision that uses the number |
| See what an average hides | Averages hide variation that can make a plan fail |
| Check data and assumptions | Right, complete, recent, like us? Then write it down |

## Practice notebooks

This lesson has eight practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. Linear Models: Proportional and Additive

- Linear means proportional and additive.
- On a graph, linear relationships are straight lines.
- Maximizing and minimizing use the same process with a different objective.

[📓 Open in Jupyter](./lesson04_concept00_linear_programming_fundamentals.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept00_linear_programming_fundamentals.ipynb)

### 2. Parameters: The Settings on a Model

- Parameters are adjustable settings that affect recommendations.
- Wrong inputs lead to wrong recommendations, even when the math is right.
- Always ask where a parameter came from.

[📓 Open in Jupyter](./lesson04_concept01_parameters_as_settings.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept01_parameters_as_settings.ipynb)

### 3. When the Past Stops Being a Guide

- Historical data shows what happened. It doesn't promise it will happen again.
- Ask what has changed since the data was collected.
- Knowing why a pattern changed helps you choose which data to use.

[📓 Open in Jupyter](./lesson04_concept02_historical_data_vs_reality.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept02_historical_data_vs_reality.ipynb)

### 4. How a Forecast Error Spreads

- Forecast errors pass through the model and become recommendation errors.
- Every decision that uses the number inherits the mistake.
- Ask for a range, not just one number.

[📓 Open in Jupyter](./lesson04_concept03_forecast_uncertainty_cascades.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept03_forecast_uncertainty_cascades.ipynb)

### 5. Which Number Should You Check First?

- Check the inputs that are both uncertain and able to move the answer.
- A quick measurement can remove a lot of doubt.
- Lesson 5 shows more ways to test a model's numbers.

[📓 Open in Jupyter](./lesson04_concept04_parameter_sensitivity.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept04_parameter_sensitivity.ipynb)

### 6. Planning on a Perfect Day

- A plan built on best-case numbers looks great and fails often.
- Optimal doesn't mean achievable.
- Ask, "Is this number what usually happens, or what we hope happens?"

[📓 Open in Jupyter](./lesson04_concept05_deterministic_optimism.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept05_deterministic_optimism.ipynb)

### 7. What an Average Hides

- Averages hide variation, and variation can make a plan fail.
- Look at the busiest and the slowest day before you trust an average.
- A plan can change by day even when one average can't.

[📓 Open in Jupyter](./lesson04_concept06_averages_hide_variation.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept06_averages_hide_variation.ipynb)

### 8. Bad Data, Bad Recommendation

- The model can't tell a typing mistake from a fact.
- Draw a quick chart of your data before you use it.
- Two mistakes can hide each other, so check again after each fix.

[📓 Open in Jupyter](./lesson04_concept07_data_quality_impact.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson04/lesson04_concept07_data_quality_impact.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
