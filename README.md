# Minesweeper AI Game

## Project Overview
This project implements an **AI agent that plays Minesweeper** — a logic-based puzzle game in which some cells on a grid contain mines.  
The AI uses **propositional logic** and **inference** to determine which cells are safe to click and which contain mines.

The graphical interface is built using **Pygame**, and the AI logic is implemented in Python within `minesweeper.py`.

---

## Objective
The goal of the AI is to:
- Mark all mines correctly without detonating any.
- Use logical reasoning to infer safe moves.
- Guess intelligently when no logical inference is possible.

---

## How It Works
Each piece of knowledge the AI stores is represented as a **Sentence**: {A, B, C, D} = 1


This means exactly **one** of the cells A, B, C, or D is a mine.  
From these sentences, the AI infers:
- If `count == 0`, all cells are **safe**.
- If `count == len(cells)`, all cells are **mines**.
- If one sentence is a subset of another, the AI infers a **new simplified sentence**.

The AI continuously updates its knowledge base by:
1. Marking known safe/mine cells.
2. Adding new logical sentences.
3. Deriving new inferences until no new knowledge can be gained.

---

## Files
| File | Description |
|------|--------------|
| `minesweeper.py` | Contains the logic for the game and AI reasoning. |
| `runner.py` | Pygame-based interface to play or watch the AI play. |
| `requirements.txt` | Lists dependencies (mainly `pygame`). |

---

## How to Run

```bash
pip install -r requirements.txt
python3 runner.py


