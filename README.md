<div align="center">

# AlgorithmsVisualizer-PyQt

An interactive desktop GUI to visualize classic algorithms — built with PyQt5 & Pygame

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyQt5](https://img.shields.io/badge/PyQt5-GUI-41CD52?style=flat-square&logo=qt&logoColor=white)](https://www.riverbankcomputing.com/software/pyqt/)
[![Pygame](https://img.shields.io/badge/Pygame-Visualization-EF5350?style=flat-square)](https://www.pygame.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

</div>

---

## About

AlgorithmsVisualizer-PyQt is a desktop application that brings algorithms to life through real-time animations. Instead of reading about how sorting or pathfinding works, you can watch it happen step by step — making it an ideal tool for learning and demonstration.

---

## Algorithms

| Category | Algorithms |
|----------|------------|
| Sorting | Bubble Sort · Insertion Sort · Merge Sort · Quick Sort · Heap Sort |
| Searching | Binary Search · Linear Search |
| Pathfinding | A\* (A-Star) |

---

## Getting Started

### Prerequisites

Python 3.8 or above is required.

```bash
python --version
```

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Kaivalya221/AlgorithmsVisualizer-PyQt.git
cd AlgorithmsVisualizer-PyQt

# 2. Install dependencies
pip install PyQt5 pygame

# 3. Run the app
cd "interface - v1.1"
python main.py
```

---

## Usage

1. Launch the app with `python main.py`
2. Select an algorithm from the main menu
3. Watch it execute visually in real time
4. Use the controls to adjust speed or restart

---

## Project Structure

```
AlgorithmsVisualizer-PyQt/
│
├── interface - v1.1/        # Main GUI application
│   ├── main.py              # Entry point
│   ├── ui.ui                # PyQt5 layout file
│   ├── ui_main.py           # Generated UI class
│   ├── ui_functions.py      # UI logic & event handlers
│   └── *.py                 # Algorithm modules
│
├── Algoritthms/             # Standalone algorithm scripts
│   ├── astar/
│   ├── bubble sort/
│   ├── insertion/
│   ├── merge sort/
│   ├── quicksort/
│   ├── heapsort/
│   ├── Binary search/
│   └── Linear search/
│
├── .gitignore
└── README.md
```

---

## Contributing

Contributions are welcome!

```bash
# 1. Fork the repo and create your branch
git checkout -b feature/NewAlgorithm

# 2. Commit your changes
git commit -m "Add: NewAlgorithm visualization"

# 3. Push and open a Pull Request
git push origin feature/NewAlgorithm
```

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
