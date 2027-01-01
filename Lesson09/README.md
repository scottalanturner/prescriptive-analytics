# Lesson 9: Scheduling and Time-Based Decisions

## Learning Objectives

By the end of this lesson, you will be able to:

- Find the jobs that control when a project ends
- Match people to demand, hour by hour
- Explain what an unfair schedule really costs
- Tell whether a schedule can be done at all
- Check a schedule for problems before you post it

## The main ideas

| You can now | What we learned |
| --- | --- |
| Find the critical path | A delay there moves the whole project |
| Match people to demand | Check every period. An average hides the gaps |
| Explain what unfair costs | People quit, and replacing them costs more |
| Tell if it can be done | Divide the hours by the people first |
| Check before you post | Gaps, rest, fairness and a bad day |

## Practice notebooks

This lesson has eight practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. What Has to Happen First

- A dependency means one job can't start until another finishes.
- Jobs on the critical path have no slack. A delay there moves the deadline.
- Help spent on other jobs doesn't finish the project sooner.

[📓 Open in Jupyter](./lesson09_concept01_time_constraints_and_dependencies.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept01_time_constraints_and_dependencies.ipynb)

### 2. Enough People on Average, and Not Enough at Noon

- Demand changes by the hour. Your staff doesn't change as easily.
- Check every period. An average hides the hours when you're short.
- Overlap shifts at the busiest time.

[📓 Open in Jupyter](./lesson09_concept02_supply_demand_matching.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept02_supply_demand_matching.ipynb)

### 3. How Long Should People Wait?

- Lower cost usually means slower service.
- A person sets the service promise. The model finds the cheapest way to keep it.
- Each extra worker helps less than the one before.

[📓 Open in Jupyter](./lesson09_concept03_cost_vs_service_tradeoffs.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept03_cost_vs_service_tradeoffs.ipynb)

### 4. Reading a Schedule Before You Post It

- A full grid can still break rules. Check each one.
- Look at the gap between shifts, not only the hours in a week.
- Look for what's unfair too. The model won't mention it.

[📓 Open in Jupyter](./lesson09_concept04_schedule_interpretation.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept04_schedule_interpretation.ipynb)

### 5. A Timeline You Can Read at a Glance

- In a Gantt chart, the length of a bar is the time a job takes.
- A gap after a bar is slack.
- It's the quickest way to show a plan to people who weren't in the room.

[📓 Open in Jupyter](./lesson09_concept05_gantt_visualization.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept05_gantt_visualization.ipynb)

### 6. The Cost of an Unfair Schedule

- The cheapest schedule on paper can create hidden costs.
- People who are overworked quit, and replacing them is expensive.
- If you want a fair schedule, tell the model. It won't think of it.

[📓 Open in Jupyter](./lesson09_concept06_fairness_vs_efficiency.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept06_fairness_vs_efficiency.ipynb)

### 7. Will It Survive Monday?

- A schedule made for a perfect day fails on an ordinary one.
- A little extra room makes a schedule robust, and it costs money.
- Test the bad days before you post the schedule.

[📓 Open in Jupyter](./lesson09_concept07_schedule_robustness.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept07_schedule_robustness.ipynb)

### 8. Can This Schedule Be Done at All?

- Divide the hours you need by the people you have before you do anything else.
- Infeasible means no schedule satisfies every rule. It isn't a software problem.
- Passing the division is the first check, not the last.

[📓 Open in Jupyter](./lesson09_concept08_feasibility_validation.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson09/lesson09_concept08_feasibility_validation.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
