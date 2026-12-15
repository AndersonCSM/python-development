# Python Development

## Abstract

This repository gathers structured courses, solved exercises, scientific computing notebooks, concurrency studies, Object-Oriented Programming modules, and practical applications written in **Python 3**. It covers introductory and intermediate programming, NumPy, Pandas, Matplotlib, SciPy, SymPy, introductory machine learning, data structures and algorithms, synchronization primitives, cellular automata simulation, and email automation. The repository is released under the **MIT License**.

---

## Introdução

Repositório de cursos, fundamentos, notebooks de computação científica e projetos práticos desenvolvidos em **Python 3**, seguindo a convenção `snake_case` da PEP 8 para módulos internos e `kebab-case` para diretórios de cursos e projetos.

---

## Estrutura do Repositório

```text
python-development/
├── LICENSE                                  # Licença MIT
├── README.md                                # Visão geral e mapa de diretórios
├── courses/                                 # Cursos completos e notebooks de estudo
│   ├── curso-em-video/                      # Exercícios 001 a 115 e módulos utilitários
│   ├── engenheiros-cientistas/              # Notebooks de NumPy, Pandas, Matplotlib, SciPy e SymPy
│   └── intro-machine-learning/              # Materiais e exercícios introdutórios de ML
├── fundamentals/                            # Fundamentos de linguagem, algoritmos e concorrência
│   ├── concurrency/                         # Cliente-servidor, Peterson, mutexes e semáforos
│   ├── data-structures-algorithms/          # Busca binária, ordenação e Triângulo de Pascal
│   └── oop/                                 # Classes, herança, polimorfismo e propriedades
└── projects/                                # Projetos práticos em Python
    ├── cellular-automata/                   # Simulador interativo de autômatos celulares
    └── sending-email/                       # Automação de envio de e-mails
```

---

## Mapa de Conteúdo

A Tabela 1 indexa os blocos de estudo e projetos mantidos no repositório.

**Tabela 1** — Índice de cursos, fundamentos e projetos em Python

| Eixo | Diretório | Conteúdo Principal |
| :--- | :--- | :--- |
| Cursos | `courses/curso-em-video/` | Exercícios `001` a `115` e pacote `utilidadesCeV` |
| Cursos | [`courses/engenheiros-cientistas/`](courses/engenheiros-cientistas/README.md) | Notebooks de computação científica com NumPy, Pandas, Matplotlib, SciPy e SymPy |
| Cursos | [`courses/intro-machine-learning/`](courses/intro-machine-learning/README.md) | Apostilas e exercícios resolvidos de ciência de dados e aprendizado de máquina |
| Fundamentos | `fundamentals/concurrency/` | Comunicação cliente-servidor, algoritmo de Peterson, mutexes e semáforos |
| Fundamentos | [`fundamentals/data-structures-algorithms/`](fundamentals/data-structures-algorithms/README.md) | Busca binária, algoritmos de ordenação e `pascal_triangle.py` |
| Fundamentos | `fundamentals/oop/` | Herança simples e múltipla, classes abstratas, polimorfismo e propriedades |
| Projetos | [`projects/cellular-automata/`](projects/cellular-automata/README.md) | Simulação gráfica de autômatos celulares em Python |
| Projetos | `projects/sending-email/` | Automação de disparo de mensagens por e-mail |

*Fonte: Elaborado pelo autor.*

---

## Como Executar

1. Clone o repositório e crie um ambiente virtual Python:
   ```bash
   git clone https://github.com/AndersonCSM/python-development.git
   cd python-development
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. Execute qualquer módulo diretamente com `python3` ou abra os notebooks em `courses/` com Jupyter.

---

## Tecnologias

- Python 3;
- Jupyter Notebook;
- NumPy, Pandas, Matplotlib, SciPy e SymPy.

---

## Licença

Este projeto está licenciado sob a **Licença MIT**, conforme descrito em [`LICENSE`](LICENSE).
