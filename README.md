# 🗼 Tower of Hanoi – AI Planner & Visualizer

An interactive web-based implementation of the **Tower of Hanoi problem**, combining recursive problem-solving and Breadth-First Search (BFS) to demonstrate algorithmic planning and state-space exploration.

🌐 **Live Demo:** [Try Tower of Hanoi](https://tanishkasrivastava00.github.io/Tower-Of-Hanoi/)

## 📌 Project Overview

The Tower of Hanoi is a classic mathematical puzzle and a well-known problem in computer science used to understand recursion, state-space search, and problem-solving strategies.

This project provides an interactive visualization of the puzzle by implementing recursive goal-state planning and BFS-based state-space exploration. It demonstrates how different algorithmic approaches can be used to reach a target configuration while following the puzzle's constraints.

## ✨ Features

- **Interactive Visualization:** Visual representation of the Tower of Hanoi puzzle.
- **Recursive Planning:** Uses recursion to generate the sequence of moves required to reach the goal state.
- **BFS State-Space Exploration:** Explores possible configurations using Breadth-First Search.
- **Rule-Based Movement:** Follows the fundamental constraints of the Tower of Hanoi problem.
- **Step-by-Step Execution:** Demonstrates the movement of disks between the three rods.
- **Web-Based Interface:** Accessible directly through a browser without additional software installation.

## 🧠 Algorithms & Concepts Used

### 1. Recursive Goal-State Planning
- Breaks the problem into smaller subproblems.
- Moves smaller disks recursively to enable the movement of larger disks.
- Builds a sequence of valid moves to reach the final configuration.
- Demonstrates the divide-and-conquer approach.

### 2. Breadth-First Search (BFS)
- Represents each possible disk arrangement as a state.
- Explores valid state transitions level by level.
- Uses a queue-based traversal strategy.
- Helps identify a path from the initial state to the target state.

### 3. State-Space Representation

The puzzle is represented as a collection of possible configurations, where:
- Each state represents the positions of all disks.
- Each valid move represents a transition between states.
- The objective is to reach the target configuration while satisfying the movement constraints.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the application |
| CSS3 | Styling and visual presentation |
| JavaScript | Application logic and interactivity |
| Recursion | Goal-state planning |
| BFS | State-space exploration |
| Git & GitHub | Version control and project hosting |
| GitHub Pages | Application deployment |

## 📂 Project Structure

```text
Tower-Of-Hanoi/
│
├── index.html       # Main application
├── .gitignore       # Git ignored files
└── README.md        # Project documentation
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser.
- Git (optional, for cloning the repository).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/tanishkasrivastava00/Tower-Of-Hanoi.git
```

**2. Navigate to the project directory**

```bash
cd Tower-Of-Hanoi
```

**3. Run the application**

Open `index.html` in your preferred web browser.

No additional dependencies or installations are required.

## 📸 Screenshots

Screenshots of the application interface and its execution can be added here to demonstrate the visualization and working of the project.

<!-- Add screenshots here -->

## 🌐 Live Deployment

The project is deployed using GitHub Pages.

**[Launch Tower of Hanoi Visualizer](https://tanishkasrivastava00.github.io/Tower-Of-Hanoi/)**

## 🎯 Learning Outcomes

- Understanding recursive problem-solving techniques.
- Applying BFS to state-space search problems.
- Understanding state representation and valid state transitions.
- Comparing algorithmic approaches to problem-solving.
- Developing and deploying an interactive web application.

## 👩‍💻 Author

**Tanishka Srivastava**

B.Tech – Computer Science and Engineering

- GitHub: [@tanishkasrivastava00](https://github.com/tanishkasrivastava00)

---

⭐ If you find this project interesting, consider giving the repository a star!
