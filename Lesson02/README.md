# Lesson 2: Decision Framing and Business Reality

## Learning Objectives

By the end of this lesson, you will be able to:

- Write a clear decision statement
- Tell decision variables from inputs
- Tell objectives from constraints, and hard constraints from soft ones
- Choose between a rule of thumb and optimization
- Decide when "good enough" is the better choice

## The main ideas

| You can now | What we learned |
| --- | --- |
| Write a decision statement | Clearly specify the choice: we need to decide what, for when |
| Tell decision variables from inputs | The model chooses variables. You know or estimate inputs |
| Tell objectives and constraints apart | Push the objective, meet the constraints. Soft ones have a price |
| Choose a rule of thumb or optimization | Rules are quick. Optimization checks for something better |
| Know when good enough is better | Balance the benefits with the cost and effort |

## Practice notebooks

This lesson has six practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. Decision Variables and Inputs: What You Choose and What You Know

- You choose decision variables. You know or estimate inputs.
- When an input changes, the best choice can change too.
- If you can't choose it, it isn't a decision variable.

[📓 Open in Jupyter](./lesson02_concept02_variables_vs_inputs.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson02/lesson02_concept02_variables_vs_inputs.ipynb)

### 2. Objectives and Constraints: The Same Number Can Be Either

- The model pushes the objective as far as it can. It only has to meet a constraint.
- The same number can be an objective in one decision and a constraint in another.
- Leave out a constraint, and you may get an answer you can't accept.

[📓 Open in Jupyter](./lesson02_concept03_objectives_vs_constraints.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson02/lesson02_concept03_objectives_vs_constraints.ipynb)

### 3. Hard and Soft Constraints: Limits and Preferences

- Hard constraints decide what is allowed.
- Soft constraints have a price. A bigger penalty makes the model try harder.
- If you mark everything as hard, there may be no answer at all.

[📓 Open in Jupyter](./lesson02_concept04_hard_vs_soft_constraints.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson02/lesson02_concept04_hard_vs_soft_constraints.ipynb)

### 4. Tradeoffs: Putting a Price on What You Give Up

- To compare two objectives, you need to say how much one is worth compared with the other.
- That number comes from people, so say it out loud.
- When two plans are close, look at what else is different.

[📓 Open in Jupyter](./lesson02_concept05_tradeoffs.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson02/lesson02_concept05_tradeoffs.ipynb)

### 5. Heuristics and Optimization: A Quick Rule or a Full Search

- A rule of thumb is fast, but it can miss a constraint it doesn't look at.
- Optimization checks the constraints and finds the best allowed choice.
- Use the effort where a better answer is worth it.

[📓 Open in Jupyter](./lesson02_concept06_heuristics_vs_optimization.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson02/lesson02_concept06_heuristics_vs_optimization.ipynb)

### 6. Good Enough or Best: When Waiting Costs More

- The best plan on paper can lose to a good plan you start today.
- Long-lasting decisions are worth more effort than short ones.
- The best decision balances the benefit with the cost and the effort.

[📓 Open in Jupyter](./lesson02_concept07_good_enough_vs_optimal.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson02/lesson02_concept07_good_enough_vs_optimal.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
