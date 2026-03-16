# Faster R-CNN Hyperparameter Optimization - Midterm Project

This repository contains the final deliverables for the Faster R-CNN HPO midterm project.

## 🚀 Deliverables
- **Final Notebook**: [out.ipynb](./out.ipynb) (Executed with all analysis and Section 13 answers)
- **Weights & Biases Dashboard**: [View Project Results](https://wandb.ai/saksdvarma-new-jersey-institute-of-technology/faster-rcnn-optuna-coco-minitrain)

## 📊 Summary of Results
- **Base mAP (COCO MiniTrain)**: 0.010
- **Optimized mAP (3-seed average)**: 0.012 ± 0.0003
- **Drone Generalization (Extra Credit)**: 0.027 (+170% improvement over baseline)

## 🛠️ Project Scope
- Optimization of Faster R-CNN using Optuna (TPE + Pruning)
- Comprehensive tracking via Weights & Biases
- Multi-stage HPO covering Optimizer, RPN, RoI Head, and Post-processing.
