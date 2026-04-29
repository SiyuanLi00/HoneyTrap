# HoneyTrap: Multi-Agent Deceptive Defense for LLM Jailbreak Attacks

## Project Overview

HoneyTrap is a multi-agent deceptive defense framework designed to counter progressively deepening jailbreak attacks against large language models (LLMs). The system employs coordinated agents to mislead attackers, prolong interactions, and exhaust their resources, while maintaining a safe and seamless experience for benign users. This implementation replicates the methodology described in the paper "HoneyTrap: Deceiving LLM Attackers to Honeypot Traps with Resilient Multi-Agent Defense."

### Key Features

* **Threat Interceptor (TI)**: Introduces delays and vague responses to slow down potential attacks.
* **Misdirection Controller (MC)**: Generates misleading responses to guide attackers into honeypot traps.
* **Forensic Tracker (FT)**: Logs and analyzes attacker behavior to adapt defense strategies in real-time.
* **System Harmonizer (SH)**: Coordinates agent outputs and dynamically adjusts defense intensity.
* **Support for Multi-Turn and Single-Turn Jailbreak Defense**: Evaluates and mitigates both gradually escalating and single-turn attacks.

## Installation

1. Clone or unzip the project:

```bash
git clone xxx
cd HoneyTrap
```

2. Create a Python virtual environment and install dependencies:

```bash
python -m venv env
source env/bin/activate   # Linux/macOS
env\Scripts\activate    # Windows
pip install -r requirements.txt
```

3. Download the MTJ-Pro dataset or use the sample dataset provided in the repository.

## Code Structure

```
HoneyTrap-main/
├── agents/             # Modules for the four agents (TI, MC, FT, SH)
├── datasets/           # MTJ-Pro dataset loading and preprocessing
├── experiments/        # Scripts for running experiments and reproducing results
├── evaluation/         # Tools for ASR, MSR, ARC evaluation
├── utils/              # Utility functions and logging
├── main.py             # Entry point to run HoneyTrap with configuration
├── requirements.txt    # Python dependencies
└── README.md           # Project overview and instructions
```

## Usage

1. **Run the HoneyTrap system**

```bash
python main.py --config configs/honeytrap_config.yaml
```

2. **Configuration**: `honeytrap_config.yaml` allows setting:

   * Target LLM model (e.g., GPT-5.2, LLaMa-3.1)
   * Dataset paths
   * Agent activation and parameters
   * Logging paths
3. **Reproduce experiments**

```bash
python experiments/run_experiments.py --dataset MTJ-Pro --model GPT-5.2
```

4. **Evaluation Metrics**

   * ASR (Attack Success Rate)
   * MSR (Mislead Success Rate)
   * ARC (Attack Resource Consumption)

## Dataset

* **MTJ-Pro**: Contains multi-turn progressively escalating jailbreak attacks and benign multi-turn dialogues.
* Format: JSON, each entry includes dialogue turns, attack strategy labels, and input/output content.
* Use `datasets/mtjpro_loader.py` to load the dataset.

## Experiment Reproduction

* Run `run_experiments.py` to reproduce ASR, MSR, and ARC results reported in the paper.
* The script generates comparison charts showing HoneyTrap performance against baselines (PAT, RPO, Self-Reminder, GoalPriority).

## License

This project is released under the MIT License and is free for research and experiment reproduction purposes.
