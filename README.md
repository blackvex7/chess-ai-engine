# Chess AI Engine

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-Minimax-blue)

## Overview

A Human vs AI Chess Engine developed in Python using Minimax and Alpha-Beta Pruning. The project demonstrates adversarial search, intelligent decision-making, board evaluation, and search optimization in a playable chess environment.

## Features

- Human vs AI gameplay
- Interactive chessboard visualization
- Minimax search algorithm
- Alpha-Beta Pruning
- Adjustable search depth from 1 to 4
- Play as White or Black
- Legal move validation
- Checkmate, stalemate and draw handling
- Material and center-control evaluation
- Move ordering optimization
- Search performance comparison
- Support for SAN and UCI move notation

## Technologies Used

- Python
- Jupyter Notebook
- python-chess
- IPython
- SVG visualization

## How It Works

1. The player enters a chess move.
2. The engine validates the move.
3. Minimax explores possible future positions.
4. Alpha-Beta Pruning reduces unnecessary search branches.
5. The evaluation function scores board positions.
6. The AI selects and plays its best evaluated move.

## Installation

```bash
git clone https://github.com/blackvex7/chess-ai-engine.git
cd chess-ai-engine
pip install python-chess jupyter
jupyter notebook
```

Open `AI project.ipynb` and run all cells.

## Gameplay

```python
play_game(human_color=chess.WHITE, depth=3)
```

Example inputs: `e4`, `Nf3`, `e2e4`.

Commands: `moves` to display legal moves, `draw` to claim an available draw, and `quit` to stop the game.

## Performance Evaluation

The notebook compares standard Minimax with Alpha-Beta Pruning using:

- Nodes explored
- Pruning cutoffs
- Execution time
- Evaluation score consistency

## Testing

The notebook includes tests for legal move selection, board state preservation, checkmate detection for both colors, and Alpha-Beta search consistency.

## Limitations

The engine uses a basic evaluation function and a maximum search depth of four. It is an educational chess engine rather than a professional competitive engine.

## Author

**Muhammad Danish Mumtaz**

BS Data Science — University of Central Punjab

GitHub: [blackvex7](https://github.com/blackvex7)

## Project Purpose

Developed as an Artificial Intelligence semester project to demonstrate practical applications of game theory, adversarial search and intelligent decision-making.
