# Dynamic Wumpus Logic Agent

A web-based knowledge-based agent that navigates a Wumpus World grid using Propositional Logic and Resolution Refutation.

## Project Overview

This application implements an intelligent agent that:
- Navigates a dynamically-sized grid with randomly placed pits and a Wumpus
- Uses propositional logic to maintain a knowledge base
- Employs resolution refutation to deduce safe cells
- Provides real-time visualization of the agent's reasoning process

## Features

- **Dynamic Grid Configuration**: Set custom grid dimensions (rows x columns)
- **Propositional Logic KB**: Maintains logical rules based on percepts
- **Resolution Engine**: Automated CNF conversion and clause resolution
- **Visual Interface**: Color-coded cells (green = safe, gray = unknown, red = danger)
- **Real-time Metrics**: Tracks inferences, steps, and percepts

## How to Run

1. Open a terminal in the project folder.

2. Install dependencies:
   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

3. Run the Flask application:
   ```powershell
   .\.venv\Scripts\python.exe app.py
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:5000
   ```

5. Configure the grid size and click "New Episode" to start.

## Student Information

- **Student ID**: F23-0559
- **Assignment**: AI Assignment 6
- **Course**: Artificial Intelligence

## Technology Stack

- Python 3.x
- Flask (web framework)
- HTML5/CSS3
- Vanilla JavaScript (ES6+)

## Project Structure

```
AI_A06_23F-0559/
├── app.py
├── logic_engine.py
├── wumpus_agent.py
├── wumpus_world.py
├── test_logic.py
├── requirements.txt
├── run.sh
├── README.md
├── REPORT.md
├── SUBMISSION.md
├── static/
│   ├── script.js
│   └── style.css
└── templates/
    └── index.html
```
