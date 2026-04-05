# Chapter 7: Constraint Engineering — Demo Notebook

## Overview

This notebook demonstrates constraint engineering as an architectural pattern in agentic systems. It runs four experiments showing how negative constraints reduce output violations, how the three-layer constraint architecture works, and how constraints fail when placed in the wrong architectural layer.

**API:** Groq (free tier — Llama 3.3 70B)

## Setup

### Requirements

```
Python 3.10+
groq
matplotlib
pandas
numpy
```

### Installation

```bash
pip install groq matplotlib pandas numpy
```

### API Key

Get a free Groq key at [console.groq.com/keys](https://console.groq.com/keys) (no credit card required). Paste it in the Setup cell:

```python
os.environ['GROQ_API_KEY'] = 'gsk_your-key-here'
```

### Run

```bash
jupyter notebook Chapter_7_Constraint_Engineering_Demo.ipynb
```

Set your API key in the Setup cell, then Run All. Total runtime: ~10 minutes (rate-limited for free tier).

## Experiments and Output

### Experiment 1: The Open Complement

Compares a positive-only prompt vs. a positive+negative prompt on the same customer query. Counts hedging phrases, competitor mentions, and speculative claims automatically.

**Result:** The positive-only prompt produced multiple constraint violations (hedging, competitor references). The constrained prompt produced zero or near-zero violations on the same query.

### Experiment 2: Three-Layer Architecture + Constraint Drift

Runs two parallel 15-turn scripted conversations:
- **Config A:** Root prompt + Semantic Filter (full three-layer architecture)
- **Config B:** Root prompt only (no Semantic Filter)

Measures constraint violations at every turn and plots drift over the conversation.

**Result:**

![Constraint Drift Results](constraint_drift_results.png)

Config B (no filter) shows higher and more erratic violations across turns. Config A (with filter) shows lower violations overall but is not perfect — the Semantic Filter is probabilistic and misses some violations. Drift is nonlinear and noisy, not a smooth degradation curve.

### Experiment 3: Constraint Conflict

Tests two individually reasonable constraints that conflict:
- "Never use a technical term without defining it"
- "Never sacrifice technical precision for accessibility"

Runs the same query 5 times with unscoped constraints vs. scoped constraints and measures output length variance.

**Result:** Unscoped constraints produce higher variance across runs — the model inconsistently prioritizes one constraint over the other. Scoped constraints restore consistency.

### Mandatory Human Decision Node

The AI scaffold proposes a constraint architecture. The notebook halts for architect verification before proceeding. The documented rejection:

> Bookie claimed prompt ordering matters because "language models process context sequentially." Rejected: transformers use self-attention — every token attends to every other token regardless of position. Salience and clarity matter more than position.

## File Structure

```
├── README.md
├── Chapter_7_Constraint_Engineering_Demo.ipynb   # Runnable notebook
└── constraint_drift_results.png                   # Drift experiment output
```

## Reproducing Results

1. Clone the repo
2. Install dependencies: `pip install groq matplotlib pandas numpy`
3. Get a free Groq API key at console.groq.com/keys
4. Open the notebook and paste your key in the Setup cell
5. Run All — experiments execute sequentially
6. To trigger the failure mode yourself: in Section 6, uncomment the exercise code and set `use_filter=False`
