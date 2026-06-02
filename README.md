# 🧠 Cliff Walking using Q-Learning (Reinforcement Learning)

## 📌 Overview
This project implements the **Q-Learning algorithm** to solve the **Cliff Walking problem** using OpenAI Gym.

The agent learns the optimal path by maximizing rewards while avoiding the cliff.

---

## 🎯 Objective
- Learn optimal policy using **off-policy learning (Q-Learning)**
- Maximize cumulative reward
- Avoid cliff penalties and reach the goal efficiently

---

## 🧩 Environment
- **Environment**: `CliffWalking-v1`
- Grid world with:
  - Start (S)
  - Goal (G)
  - Cliff (large negative reward)

---

## ⚙️ Algorithm: Q-Learning

### 🔁 Workflow
1. Observe current state \( S_t \)
2. Choose action \( A_t \) using ε-greedy policy
3. Take action → get reward \( R_{t+1} \), next state \( S_{t+1} \)
4. Update Q-value using max future reward

---

## 🔥 Update Rule

Q(s, a) = Q(s, a) + α [ R + γ maxₐ Q(s', a) − Q(s, a) ]


Where:
- α → learning rate  
- γ → discount factor  
- ε → exploration probability  

---

## 🎲 Exploration Strategy
- Uses **ε-greedy policy**
- With probability ε → random action (explore)
- With probability (1-ε) → best action (exploit)

---

## 🚀 Features
- Off-policy learning (Q-Learning)
- Faster convergence than SARSA
- Learns optimal policy independent of behavior

---

## 📊 Results
- Agent learns optimal shortest path
- More aggressive than SARSA
- May take risky paths near the cliff

---

## ▶️ How to Run

```bash
pip install gym numpy
