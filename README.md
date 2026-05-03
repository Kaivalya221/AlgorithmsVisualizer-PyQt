<div align="center">

# 🧠 AlgorithmsVisualizer-PyQt

**An interactive GUI tool to visualize classic algorithms — built with PyQt5 & Pygame**

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-GUI-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-Visualization-EF5350?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

<br/>

![App Screenshot](algomainframe.jpg)

</div>

---

## 📌 About The Project

**AlgorithmsVisualizer-PyQt** is a desktop GUI application that brings algorithms to life through real-time visual animations. Instead of just reading about how sorting or pathfinding works, you can *watch it happen* step by step — making it a great learning and demonstration tool.

---

## ✨ Algorithms Visualised

| Category | Algorithm |
|---|---|
| 🔃 Sorting | Bubble Sort, Insertion Sort, Merge Sort, Quick Sort, Heap Sort |
| 🔍 Searching | Binary Search, Linear Search |
| 🗺️ Pathfinding | A\* (A-Star) |

---

## 🛠️ Built With

- [Python 3.8+](https://www.python.org/)
- [PyQt5](https://www.riverbankcomputing.com/software/pyqt/) — Desktop GUI framework
- [Pygame](https://www.pygame.org/) — Visual rendering for algorithm animations

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8 or above installed.

```bash
python --version
```

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/AlgorithmsVisualizer-PyQt.git
cd AlgorithmsVisualizer-PyQt
```

2. **Install dependencies**

```bash
pip install PyQt5
pip install pygame
```

3. **Run the application**

```bash
cd "interface - v1.1"
python main.py
```

---

## 🖥️ Usage

- Launch the app using `python main.py`
- Select any algorithm from the main menu
- Watch the algorithm execute visually in real time
- Use controls to adjust speed or restart the visualization

---

## 📁 Project Structure

```
AlgorithmsVisualizer-PyQt/
│
├── interface - v1.1/        # Main application entry point
│   ├── main.py              # App launcher
│   ├── ui.ui                # PyQt5 UI layout
│   ├── ui_main.py           # Generated UI class
│   ├── ui_functions.py      # UI logic and event handlers
│   └── *.py                 # Individual algorithm modules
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
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/NewAlgorithm`)
3. Commit your changes (`git commit -m 'Add new algorithm: XYZ'`)
4. Push to the branch (`git push origin feature/NewAlgorithm`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
