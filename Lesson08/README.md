# Lesson 8: Logical Constraints and Advanced Integer Decision Models

## Learning Objectives

By the end of this lesson, you will be able to:

- Turn a company policy into an if-then rule
- Explain what an indicator variable does
- Tell three kinds of two-option rules apart
- Find policies that cannot all be true
- Say whether a result was chosen or required

## The main ideas

| You can now | What we learned |
| --- | --- |
| Turn a policy into a rule | Find the trigger (IF) and the requirement (THEN) |
| Explain an indicator | A switch that turns rules on when a condition is true |
| Tell three rules apart | At least one, at most one, both or neither |
| Find a conflict | No plan means two or more rules can’t all be true |
| Say chosen or required | It helps the objective, or a rule forced it |

## Practice notebooks

This lesson has six practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. If We Do This, Then We Must Do That

- A yes-or-no variable can't say that one choice depends on another. A logical constraint can.
- Put the rule inside the model. Don't count on catching it later.
- A rule can change the whole decision.

[📓 Open in Jupyter](./lesson08_concept01_introduction_to_logical_constraints.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept01_introduction_to_logical_constraints.ipynb)

### 2. The Switch: Indicator Variables

- An indicator variable signals whether a condition is active.
- When it turns on, the rules tied to it must be followed.
- The switch doesn't make the decision. It connects one decision to another.

[📓 Open in Jupyter](./lesson08_concept02_indicator_variables_and_if_then_logic.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept02_indicator_variables_and_if_then_logic.ipynb)

### 3. Three Rules for Two Choices

- Either-or means at least one. Mutually exclusive means at most one.
- Complementary means both or neither.
- If you mean exactly one, say "exactly one."

[📓 Open in Jupyter](./lesson08_concept03_either_or_mutually_exclusive_and_complementary_choices.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept03_either_or_mutually_exclusive_and_complementary_choices.ipynb)

### 4. When Policies Collide

- Infeasible means that two or more rules can't all be satisfied.
- Drop one rule at a time to find the ones that conflict.
- Then ask a person which rule should change.

[📓 Open in Jupyter](./lesson08_concept04_policy_stacks_indicators_and_infeasibility.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept04_policy_stacks_indicators_and_infeasibility.ipynb)

### 5. Chosen or Required?

- A yes is either chosen for the objective or required by a rule.
- To find out which, remove the rule and solve again.
- Explain required items by naming the decision that caused them.

[📓 Open in Jupyter](./lesson08_concept05_interpreting_logically_constrained_solutions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept05_interpreting_logically_constrained_solutions.ipynb)

### 6. Putting It Together: Which Clinics to Open

- Write each policy as its own line, and say which kind of rule it is.
- Draw the rules. It's easier to see what connects to what.
- Solve again without a rule to see what the rule costs.

[📓 Open in Jupyter](./lesson08_concept06_capstone_logical_policies_example.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson08/lesson08_concept06_capstone_logical_policies_example.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
