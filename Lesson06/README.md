# Lesson 6: Network and Flow Decisions in Business

## Learning Objectives

By the end of this lesson, you will be able to:

- Describe a problem as nodes, links and flow
- Compare flow with capacity, hour by hour
- Find the bottleneck that sets the pace
- Find the one failure that stops a supply chain
- Balance cost, speed and reliability, and question a network solution

## The main ideas

| You can now | What we learned |
| --- | --- |
| Describe a network | Nodes are places, links connect them, flow is what moves |
| Compare flow with capacity | Use the rate per hour, not the total for the day |
| Find the bottleneck | In a chain, the lowest capacity sets the pace |
| Find what stops a supply chain | Resilience depends on structure, not just more suppliers |
| Balance tradeoffs and question solutions | Improving one objective may worsen another. Check assumptions |

## Practice notebooks

This lesson has seven practice notebooks. There is nothing to hand in. Each one ends with a **Your turn** section: predict a result, change one number, and check your answer.

### 1. Networks: Nodes, Links and What Flows

- Nodes are places or decision points. Links connect them. Flow is anything that moves.
- Draw the network first. Weak spots are easier to see than to read.
- The same idea works for roads, pipes, computers and people.

[📓 Open in Jupyter](./lesson06_concept01_networks_as_nodes_and_links.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept01_networks_as_nodes_and_links.ipynb)

### 2. Flow and Capacity: Per Hour, Not Per Day

- Flow is anything that moves through the network: goods, people or information.
- Capacity limits how much can move in an hour or a minute.
- Compare capacity with the busiest hour, not with the daily total.

[📓 Open in Jupyter](./lesson06_concept02_flow_and_capacity.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept02_flow_and_capacity.ipynb)

### 3. Bottlenecks: The Slowest Step Sets the Pace

- In a chain, the bottleneck decides how much gets through.
- Improving any other step changes nothing.
- When you fix a bottleneck, look for the next one.

[📓 Open in Jupyter](./lesson06_concept03_bottlenecks.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept03_bottlenecks.ipynb)

### 4. Cost, Speed and Reliability: Pick Two

- Cost, speed and reliability usually pull against each other.
- Count the cost of waiting and the cost of being late, not only the shipping bill.
- The right route depends on what you're moving.

[📓 Open in Jupyter](./lesson06_concept04_network_tradeoffs.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept04_network_tradeoffs.ipynb)

### 5. Checking a Network Solution Against the Real World

- A network solution depends on assumptions about structure, capacity and cost.
- A plan that looks cheaper may simply be impossible.
- Show the plan to the people who work on the network.

[📓 Open in Jupyter](./lesson06_concept05_interpreting_network_solutions.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept05_interpreting_network_solutions.ipynb)

### 6. Supply Chains: The One Failure That Stops Everything

- Resilience depends on how the network is built, not on how many suppliers it has.
- Remove each node in turn, and see what stops.
- Protect the node that stops everything first.

[📓 Open in Jupyter](./lesson06_concept06_supply_chain_networks.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept06_supply_chain_networks.ipynb)

### 7. Common Pitfalls: The Road That Changes at 8 a.m.

- Capacity and travel time can change with the hour, the day or the season.
- A model can't recommend a place it doesn't know about.
- A mistake that shows up only sometimes is the hardest one to notice.

[📓 Open in Jupyter](./lesson06_concept07_modeling_pitfalls.ipynb) | [🔗 Open in Google Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson06/lesson06_concept07_modeling_pitfalls.ipynb)

## Running the notebooks

Open a notebook in Google Colab or Jupyter and run the cells in order, starting at the top. The first code cell installs anything it needs.
