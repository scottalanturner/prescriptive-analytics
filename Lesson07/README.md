# Lesson 7: Integer Decisions and Discrete Choices

## Learning Objectives

By the end of this lesson, you will be able to:

- Tell a discrete decision from a continuous one
- Explain why rounding can break a plan
- Read a cost that moves in steps
- Find rules that leave no whole-number plan
- Explain a whole-number recommendation to your boss

## The main ideas

| You can now | What we learned |
| --- | --- |
| Tell discrete from continuous | Discrete answers must be whole: people, places, vehicles |
| Explain why rounding fails | It can break a constraint, even at 4.02 |
| Read steps | In-between results can be impossible |
| Find rules that leave no plan | Few whole-number plans, so conflicts remove them all |
| Explain a whole-number answer | Say why it is whole and why it can’t change a little |

## Practice notebooks

This lesson has seven practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. You Can't Send 3.25 Vans

- A discrete decision must end in a whole number.
- A continuous decision can be any number.
- With discrete decisions, costs move in steps.

[📓 Open in Jupyter](./lesson07_concept01_discrete_vs_continuous_decisions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept01_discrete_vs_continuous_decisions.ipynb)

### 2. Telling the Model to Use Whole Numbers

- Ask for whole numbers from the start. Don't round at the end.
- Rounding up can break the budget, and rounding down can waste it.
- Yes-or-no choices are whole numbers too: 0 or 1.

[📓 Open in Jupyter](./lesson07_concept02_integer_constraints_in_modeling.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept02_integer_constraints_in_modeling.ipynb)

### 3. When No Whole Number Works

- Rounding can break a constraint, up or down.
- Sometimes no whole number works, and it's better to know that now.
- When nothing works, ask which rule could move.

[📓 Open in Jupyter](./lesson07_concept03_feasibility_challenges_with_integers.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept03_feasibility_challenges_with_integers.ipynb)

### 4. Steps and Gaps

- Discrete tradeoffs make steps and gaps, not smooth curves.
- Some in-between results are impossible.
- Find out how close you are to the next step.

[📓 Open in Jupyter](./lesson07_concept04_discrete_tradeoffs_and_gaps.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept04_discrete_tradeoffs_and_gaps.ipynb)

### 5. Explaining a Whole-Number Recommendation

- Say why the answer is a whole number, and why a small adjustment isn't possible.
- Show the next-best plan. It may be very different and almost as good.
- A little more money may change nothing, or everything.

[📓 Open in Jupyter](./lesson07_concept05_interpreting_integer_solutions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept05_interpreting_integer_solutions.ipynb)

### 6. Too Many Rules

- Whole-number problems have fewer plans, so conflicting rules can remove all of them.
- Every rule can sound reasonable and still leave nothing.
- Find the rules that conflict before you ask for more money.

[📓 Open in Jupyter](./lesson07_concept06_over_constraining_with_integers.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept06_over_constraining_with_integers.ipynb)

### 7. Putting It Together: How Many Trucks?

- Ask for whole numbers, then check every rule.
- Show the next-best plan and what it costs.
- Explain why the plan can't be adjusted by a little.

[📓 Open in Jupyter](./lesson07_concept07_comprehensive_discrete_example.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson07/lesson07_concept07_comprehensive_discrete_example.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
