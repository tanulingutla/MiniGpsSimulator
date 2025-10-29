# GPS Simulator (SFML)

A real-time **GPS pathfinding simulator** built using **C++** and **SFML (Simple and Fast Multimedia Library)**.  
This project demonstrates grid-based pathfinding and visualizes a moving "vehicle" following the shortest path computed using the **A* algorithm**.  

The simulator is designed to mimic how GPS systems navigate through a map with obstacles, providing an educational demonstration of **pathfinding algorithms** and **visual simulation**.

---

## Features

- **Grid-based environment:** The map is represented as a 2D grid of cells.
- **Random obstacles:** Cells are randomly blocked to simulate roads or barriers.
- **Start and end points:** The simulator automatically sets a start (top-left) and end (bottom-right) point for navigation.
- **A* pathfinding algorithm:** Finds the shortest path from start to end using Euclidean distance as the heuristic.
- **Real-time simulation:** A vehicle moves along the computed path step by step.
- **Dynamic visualization:** 
  - Obstacles and free spaces are clearly distinguished on the grid.
  - The shortest path is drawn as a line connecting traversable cells.
  - The moving vehicle updates its position in real-time along the path.

---

## Dependencies

- **C++17** or later
- **SFML 2.5+** (Graphics, Window, System modules)

**Installation hints:**
- **Windows:** Follow the official guide [here](https://www.sfml-dev.org/tutorials/2.5/start-vc.php)
- **Linux (Ubuntu):**  
  ```bash
  sudo apt-get install libsfml-dev
