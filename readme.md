# 🚀 Deep Q-Network (DQN) for LunarLander-v2

This project implements a Deep Q-Network (DQN) agent **from scratch** to solve the [LunarLander-v2](https://www.gymlibrary.dev/environments/box2d/lunar_lander/) environment from OpenAI Gym. The agent learns to control a lunar lander and guide it safely to a landing zone between two flags using reinforcement learning.

Built entirely using **PyTorch**, this project avoids any pre-built RL libraries and focuses on understanding the full DQN pipeline end to end.

---

## 📌 Features

- Full DQN implementation using PyTorch
- Custom Q-Network with LeakyReLU activations
- Experience replay buffer using `deque`
- Soft target network updates
- Epsilon-greedy exploration with exponential decay
- Convergence analysis via reward plots, histograms, and video tests

---

## 🧠 Environment

- **Environment**: LunarLander-v2 (OpenAI Gym)
- **State space**: 8 continuous features (position, velocity, angle, leg contacts)
- **Action space**: 4 discrete actions
  - `0`: Do nothing  
  - `1`: Fire left orientation engine  
  - `2`: Fire main engine  
  - `3`: Fire right orientation engine

---

## 🛠 Dependencies

- Python 3.x
- `gym`
- `torch`
- `numpy`
- `matplotlib`

Install with:

```bash
pip install gym[box2d] torch numpy matplotlib
