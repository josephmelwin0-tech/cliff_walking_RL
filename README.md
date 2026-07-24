# Cliff Walking Reinforcement Learning: Q-Learning vs. SARSA

A comparative study of **Q-Learning** (Off-Policy) and **SARSA** (On-Policy) reinforcement learning agents in the classic **Cliff Walking** gridworld environment using Gymnasium.

---

## 🎮 The Environment: Cliff Walking

Cliff Walking is a gridworld environment (`CliffWalking-v1`) of size **4x12**. 

* **Start State:** Bottom-left corner `[3, 0]` (State 36)
* **Goal State:** Bottom-right corner `[3, 11]` (State 47)
* **The Cliff:** The region in between the start and the goal on the bottom row `[3, 1]` to `[3, 10]`.
* **Rewards:** 
  * Each transition step incurs a reward of `-1`.
  * Stepping into the cliff incurs a penalty of `-100` and resets the agent to the start state.

### Layout Visualization

Here is the conceptual layout of the gridworld:

![Cliff Walking Layout](./cliff_walking_layout.jpg)

---

## ⚖️ Algorithm Comparison: Off-Policy vs. On-Policy

This project highlights the fundamental difference in how **Q-Learning** and **SARSA** handle exploration during learning:

| Feature | Q-Learning (Off-Policy) | SARSA (On-Policy) |
| :--- | :--- | :--- |
| **Path Learned** | **Optimal Path** (Length 13, Reward -13) | **Safe Path** (Length 17, Reward -17) |
| **Behavior** | Navigates directly along the edge of the cliff. | Navigates one row above the cliff. |
| **Risk Tolerance** | Assumes the agent will act greedily at the next step, ignoring exploration risk. | Considers the current exploration probability ($\epsilon$), learning a path that minimizes the chance of falling off the cliff due to random exploration steps. |

### Path Visualization in Action
* **Q-Learning Path:** `Start ➔ Up ➔ Right x 11 ➔ Down ➔ Goal` (13 steps, optimal but high risk)
* **SARSA Path:** `Start ➔ Up ➔ Up ➔ Right x 11 ➔ Down ➔ Down ➔ Goal` (17 steps, safe from random $\epsilon$-greedy exploratory actions)

---

## 🛠️ Setup & Installation

Follow these steps to set up the project locally and run the notebooks.

### Prerequisites
Make sure you have **Python 3.8+** and **pip** installed.

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd <repository-folder>
```

### 2. Install Dependencies
Install the required packages (`gymnasium`, `numpy`, `pygame` for rendering):
```bash
pip install gymnasium numpy pygame
```

### 3. Run the Notebooks
Start the Jupyter Notebook server and run the experiments:
```bash
jupyter notebook
```
Open and run:
* `Q_Learning.ipynb` to train the Q-learning agent.
* `SARSA.ipynb` to train the SARSA agent.

---

## 💻 Tech Stack & Tools
* **Language:** Python 3
* **Environments:** [Gymnasium](https://gymnasium.farama.org/) (formerly OpenAI Gym)
* **Libraries:** NumPy, Pygame (for visualization)
* **Workspace:** Jupyter Notebook
