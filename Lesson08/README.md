# Lesson 8: Logical Constraints and Advanced Integer Decision Models

This lesson shows how real policies, such as "if we open the night shift, we must assign a supervisor," become rules that a model has to follow.

## Learning Objectives

By the end of this lesson, you will be able to:

- Rewrite a business policy as a clear IF-THEN rule
- Explain what an indicator variable does
- Tell either-or, mutually exclusive and complementary choices apart
- Find the policies that conflict when a model has no solution
- Explain whether a recommendation was a free choice or was forced by a rule

## Notebooks

There are six notebooks, one per concept. Work through them in order.

### Notebook 1: Introduction to Logical Constraints

Staff a night shift with and without the rule "if the night shift is open, a supervisor must be assigned."

**Key learning**: Yes/no decisions alone are not enough. Policy rules have to be written into the model.

[📓 Open in Jupyter](./lesson08_concept01_introduction_to_logical_constraints.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept01_introduction_to_logical_constraints.ipynb)

### Notebook 2: Indicator Variables and IF-THEN Logic

Choose technology projects when any AI project also requires a data governance project.

**Key learning**: An indicator variable acts as a switch that turns a policy on when its condition is met.

[📓 Open in Jupyter](./lesson08_concept02_indicator_variables_and_if_then_logic.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept02_indicator_variables_and_if_then_logic.ipynb)

### Notebook 3: Either-Or, Mutually Exclusive, and Complementary Choices

Compare three rules for picking between two vendors.

**Key learning**: Small wording differences in a policy allow different combinations.

[📓 Open in Jupyter](./lesson08_concept03_either_or_mutually_exclusive_and_complementary_choices.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept03_either_or_mutually_exclusive_and_complementary_choices.ipynb)

### Notebook 4: Policy Stacks, Indicators, and Infeasibility

Add one policy too many to a shift schedule, then find the two that conflict.

**Key learning**: When no solution exists, relax one rule at a time to find the conflict.

[📓 Open in Jupyter](./lesson08_concept04_policy_stacks_indicators_and_infeasibility.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept04_policy_stacks_indicators_and_infeasibility.ipynb)

### Notebook 5: Interpreting Logically Constrained Solutions

Explain why each project in a portfolio was selected.

**Key learning**: Some choices improve the goal. Others were forced by a rule.

[📓 Open in Jupyter](./lesson08_concept05_interpreting_logically_constrained_solutions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept05_interpreting_logically_constrained_solutions.ipynb)

### Notebook 6: Capstone: Combining the Rules

Choose which of three facilities to open under three policies at once.

**Key learning**: If-then, either-or and mutually exclusive rules can work together in one model.

[📓 Open in Jupyter](./lesson08_concept06_capstone_logical_policies_example.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept06_capstone_logical_policies_example.ipynb)
