# When Does Knowledge Distillation Help Compact Prompt-Level Safety Classifiers?

Official code, configurations, and results for the paper:

> **When Does Knowledge Distillation Help Compact Prompt-Level Safety Classifiers?**

## Overview
This repository contains the implementation and experimental artifacts for studying when and why knowledge distillation improves compact (small) models on prompt-level safety classification. We compare teacher–student distillation setups against baselines across model sizes, data conditions, and distillation objectives.

## Repository Structure
- `code/`: Training, distillation, and evaluation scripts.
- `configs/`: YAML/JSON configuration files for all experiments (teacher/student pairs, temperatures, loss weights, seeds).
- `results/`: Final metrics, logs, and evaluation outputs reported in the paper.
- `scripts/`: Helper scripts to reproduce tables and figures.

## Datasets
All datasets are publicly available:
- [Dataset 1 name + link] — used for training / distillation.
- [Dataset 2 name + link] — used for evaluation.

## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
