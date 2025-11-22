# Lazy – Go AI based on TamaGo

Lazy is a Go AI engine based on [kobanium/TamaGo](https://github.com/kobanium/TamaGo).  
It uses the training framework provided by TamaGo and extends it with modified neural networks, input features, and training data.

## Overview

- Game: Go (Baduk, Weiqi)
- Base project: [TamaGo](https://github.com/kobanium/TamaGo)
- Purpose:
  - Self-play training
  - Model evaluation and analysis
  - Experiments on network architecture and input representations

Lazy is a custom Go AI created by modifying TamaGo and publishing the result.

## Main differences from TamaGo

Lazy modifies and extends TamaGo in the following aspects:

- Neural network architecture  
  Updated network structure and hyperparameters.
- Input features  
  Revised feature planes to provide richer board state information.
- Training data (game records)  
  Uses different game records as training data, depending on the target strength and style.

## Project structure

```text
Lazy/
├── nn/          # Neural network code
├── board/       # Board representation and rules
├── mcts/        # Search logic
├── gtp/         # GTP interface (if used)
├── common/      # Shared utilities
├── data/        # Local data (not published on GitHub)
├── model/       # Trained models (not published on GitHub)
├── selfplay/    # Self-play logs and results
├── sgf/         # SGF game records
├── img/         # Plots and images
├── doc/         # Notes and documentation
└── README.md
```
