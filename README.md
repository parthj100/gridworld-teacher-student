# Gridworld Simple Experiment
## Teacher-Student Distillation - Proof of Concept

A simple proof-of-concept demonstrating teacher-student knowledge distillation for latency reduction in agent systems.

---

## 📋 Overview

**Task:** Navigate a 2D gridworld from random start to goal position

**Purpose:** Validate that teacher-student distillation works before scaling to complex vision tasks

---

## 🎯 Approach

### Teacher (Cloud/Off-Device)
- **Model:** PPO-trained MLP (~1K parameters)
- **Training:** Reinforcement learning (100K timesteps)
- **Simulated Latency:** 50ms upload + 50ms download = 100ms

### Student (Mobile/On-Device)
- **Model:** Small MLP (~1.6K parameters)
- **Training:** Behavioral cloning from teacher demonstrations
- **Latency:** ~1-2ms (local inference only)

### Hybrid
- Student runs locally
- Queries teacher every 10 steps for hints

---

## 🚀 Quick Start

### 1. Setup Environment

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Run Complete Pipeline

```bash
# Train teacher (~30 seconds)
python scripts/train_teacher.py

# Distill student (~10 seconds)
python scripts/distill_student.py

# Evaluate all modes (~10 seconds)
python scripts/eval_compare.py

# Visualize (optional)
python scripts/visualize_agent.py
```

---

## 📊 Expected Results

| Mode | Success Rate | Latency (ms) | Bandwidth (bytes) |
|------|--------------|--------------|-------------------|
| **Teacher (cloud)** | 100% | ~110 | ~100 |
| **Student (on-device)** | 100% | ~1.4 | 0 |
| **Hybrid** | 100% | ~3.2 | ~32 |

**Key Findings:**
- ✅ 78x latency reduction
- ✅ 100% bandwidth savings (on-device)
- ✅ Zero quality loss

---

## 📁 Project Structure

```
gridworld_simple_experiment/
├── envs/
│   └── gridworld.py          # 5x5 gridworld environment
├── models/
│   └── student.py            # Small MLP student model
├── scripts/
│   ├── train_teacher.py      # Train PPO teacher
│   ├── distill_student.py    # Distill student from teacher
│   ├── eval_compare.py       # Evaluate all modes
│   └── visualize_agent.py    # Visualize agents
├── results/                  # Saved models and logs
├── requirements.txt
└── README.md
```

---

## 🎓 What This Demonstrates

1. **Knowledge distillation works** - Student learns from teacher
2. **Latency matters** - Network delays dominate inference time
3. **Bandwidth costs** - Small payloads still add up
4. **Hybrid approach** - Balance between quality and speed

---

## ⚡ Key Takeaways

- ✅ Simple baseline validates the approach
- ✅ Fast to run (~1 minute total)
- ✅ Easy to understand and debug
- ✅ Foundation for more complex experiments

---

## 🔄 Next Steps

After validating this baseline, see the **vision_ar_experiment** project for a more realistic AR scenario with:
- Visual observations (32×32 RGB images)
- CNN architectures (teacher: 420K params, student: 26K params)
- Realistic bandwidth costs (3KB per frame)
- 16x model compression

---

## 📝 Technical Details

### Environment
- **State:** 4 floats (agent_x, agent_y, goal_x, goal_y)
- **Actions:** 5 (up, down, left, right, stay)
- **Reward:** +1.0 for reaching goal, -0.01 per step
- **Episode Length:** Max 50 steps

### Models
- **Teacher:** Stable-Baselines3 PPO with MlpPolicy
- **Student:** 2-layer MLP (4 → 32 → 32 → 5)
- **Loss:** Cross-entropy (behavioral cloning)

### Metrics
- **Success Rate:** % of episodes reaching goal
- **Latency:** Time per action (ms)
- **Bandwidth:** Bytes transmitted per episode
- **Steps:** Average steps to goal

---

## 🐛 Troubleshooting

**Teacher not reaching 100% success?**
- Increase `total_timesteps` in `train_teacher.py`

**Student worse than teacher?**
- Collect more demonstrations (increase episodes)
- Train longer (more epochs)

**Visualization not showing?**
- Make sure matplotlib backend is configured
- Try `export MPLBACKEND=TkAgg` before running

---

## 📚 References

- Stable-Baselines3: https://stable-baselines3.readthedocs.io/
- Knowledge Distillation: Hinton et al. 2015
- PPO: Schulman et al. 2017

---

## ✨ This is a Minimal Baseline

For realistic AR experiments with vision models, see: **../vision_ar_experiment/**

