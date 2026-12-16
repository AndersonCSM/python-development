# Python Development

Structured courses, programming fundamentals, scientific computing notebooks, concurrency studies, Object-Oriented Programming modules, and practical applications written in **Python 3**. Internal modules follow PEP 8 `snake_case`, while course and project directories use `kebab-case`.

## Repository Structure

```text
python-development/
├── LICENSE                                  # MIT License
├── README.md                                # Overview and directory map
├── courses/                                 # Structured courses and study notebooks
│   ├── curso-em-video/                      # Exercises 001 to 115 and utility package
│   ├── engenheiros-cientistas/              # NumPy, Pandas, Matplotlib, SciPy, and SymPy notebooks
│   └── intro-machine-learning/              # Introductory machine learning guides and exercises
├── fundamentals/                            # Language fundamentals, algorithms, and concurrency
│   ├── concurrency/                         # Client-server, Peterson algorithm, mutexes, and semaphores
│   ├── data-structures-algorithms/          # Binary search, sorting, and Pascal triangle
│   └── oop/                                 # Classes, inheritance, polymorphism, and properties
└── projects/                                # Standalone practical Python projects
    ├── cellular-automata/                   # Interactive cellular automata simulator
    └── sending-email/                       # Automated email dispatch script
```

## Content Index

| Track | Directory | Primary Content |
| :--- | :--- | :--- |
| Courses | `courses/curso-em-video/` | Exercises `001` to `115` and `utilidadesCeV` package |
| Courses | [`courses/engenheiros-cientistas/`](courses/engenheiros-cientistas/README.md) | Scientific computing notebooks with NumPy, Pandas, Matplotlib, SciPy, and SymPy |
| Courses | [`courses/intro-machine-learning/`](courses/intro-machine-learning/README.md) | Guides and solved exercises in data science and machine learning |
| Fundamentals | `fundamentals/concurrency/` | Client-server communication, Peterson algorithm, mutexes, and semaphores |
| Fundamentals | [`fundamentals/data-structures-algorithms/`](fundamentals/data-structures-algorithms/README.md) | Binary search, sorting algorithms, and `pascal_triangle.py` |
| Fundamentals | `fundamentals/oop/` | Single and multiple inheritance, abstract classes, polymorphism, and properties |
| Projects | [`projects/cellular-automata/`](projects/cellular-automata/README.md) | Visual cellular automata simulation in Python |
| Projects | `projects/sending-email/` | Automated email delivery utility |

## Quick Start

```bash
python3 -m venv .venv && source .venv/bin/activate
python3 fundamentals/data-structures-algorithms/pascal_triangle.py
```

## License

This repository is licensed under the **MIT License**, available in [`LICENSE`](LICENSE).
