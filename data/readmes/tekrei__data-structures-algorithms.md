# Data Structures and Algorithms

Implementations and small demonstrations of data structures and algorithms in
Java, C++, and Python. Each language project keeps its own build configuration,
dependencies, and detailed guide.

[![CI](https://github.com/tekrei/data-structures-algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/tekrei/data-structures-algorithms/actions/workflows/ci.yml)
[![Java 25+](https://img.shields.io/badge/Java-25%2B-orange.svg)](https://openjdk.org/projects/jdk/25/)
[![C++26](https://img.shields.io/badge/C%2B%2B-26-blue.svg)](https://isocpp.org/std/status)
[![Python 3.13+](https://img.shields.io/badge/Python-3.13%2B-yellow.svg)](https://www.python.org/downloads/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache--2.0-green.svg)](./LICENSE)

> These examples are intended for learning and experimentation; they are not
> production-ready libraries.

## Repository structure

```text
data-structures-algorithms/
├── java/       # Maven project; Java 25 bytecode, tested on JDK 25 and 27
├── cpp/        # CMake project; C++26 mode and CTest coverage
├── python/     # uv project; Python 3.13+ and a committed uv.lock
└── .github/    # CI workflow
```

## Implementations

| Language | Examples |
| :--- | :--- |
| [Java](./java/) | Stacks, queues, singly and doubly linked lists, binary and AVL trees, heaps, graphs, disjoint sets, Kruskal's and Prim's minimum spanning forests, sorting, and searching. |
| [C++](./cpp/) | Binary search trees, weighted graph traversal and shortest paths, disjoint sets, Kruskal's and Prim's minimum spanning forests, sorting, searching, templates, and small utility examples. |
| [Python](./python/) | Binary search and AVL trees, graph traversal and shortest paths, disjoint sets, Kruskal's and Prim's minimum spanning forests, sorting, searching, Huffman coding, knapsack, numerical methods, and plotting. |

## Requirements

| Project | Supported toolchain |
| :--- | :--- |
| Java | JDK 25 or newer; Maven 3.10.2 recommended. The build targets Java 25 and CI also checks JDK 27. |
| C++ | A compiler with C++26 support; CMake 3.25 minimum, CMake 4.5.1 recommended. |
| Python | Python 3.13 or newer; uv 0.13.13 recommended. |

Version recommendations reflect the latest stable releases checked on
2026-12-05. Newer compatible versions can also be used.

## Quick start

### Java

```bash
cd java
mvn clean verify
java -jar target/java-1.0.jar
```

See [java/README.md](./java/README.md) for the module overview and details.

### C++

```bash
cmake -S cpp -B cpp/build -DCMAKE_BUILD_TYPE=Release
cmake --build cpp/build --parallel
ctest --test-dir cpp/build --output-on-failure
./cpp/build/dsalgorithms-cpp
```

See [cpp/README.md](./cpp/README.md) for compiler and build notes.

### Python

```bash
cd python
uv sync --locked --all-groups
uv run --locked python -m unittest discover -s tests -v
uv run --locked --all-groups ruff check .
uv run --locked python sorting.py
```

Run package modules from the `python/` directory, for example:

```bash
uv run --locked python -m knapsack.greedy
uv run --locked python -m knapsack.brute_force
```

See [python/README.md](./python/README.md) for dependency and example details.

## Learning resources

### General

* [Introduction to Algorithms, 4th edition — Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
* [Dictionary of Algorithms and Data Structures](https://xlinux.nist.gov/dads/)
* [Big-O Algorithm Complexity Cheat Sheet](https://bigocheatsheet.com/)
* [Open Data Structures — Pat Morin](https://opendatastructures.org/)
* [Data Structures and Algorithms The Basic Toolbox — Kurt Mehlhorn and Peter Sanders](https://link.springer.com/book/9783540779773)
* [Elementary Algorithms](https://web.archive.org/web/https://sites.google.com/site/algoxy/home)
* [Data Structure and Algorithms Tutorial](https://www.tutorialspoint.com/data_structures_algorithms/index.htm)
* [CP-Algorithms](https://cp-algorithms.com/)

### C++

* [Data Structures and Algorithms in C++, 2nd edition — Michael T. Goodrich, Roberto Tamassia, David M. Mount](https://www.wiley.com/en-us/shop/data-structures-and-algorithms-in-c-2nd-edition-p-9780470383278)
* [Algorithms and data structures in C/C++](https://www.cprogramming.com/algorithms-and-data-structures.html)
* [A Tour of C++, 3rd edition — Bjarne Stroustrup](https://www.stroustrup.com/tour3.html)
* [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
* [LearnCpp.com](https://www.learncpp.com/)

### Java

* [Data Structures and Algorithm Analysis in Java, 3rd edition — Mark Allen Weiss](https://users.cis.fiu.edu/~weiss/#dsaajava3)
* [Data Structures and Algorithms in Java, 6th edition — Michael T. Goodrich, Roberto Tamassia, Michael H. Goldwasser](https://www.wiley.com/en-us/Data+Structures+and+Algorithms+in+Java%2C+6th+Edition-p-9781118771334)
* [Data Structures and Problem Solving Using Java, 4th edition — Mark Allen Weiss](https://users.cis.fiu.edu/~weiss/#dsj4)
* [Effective Java, 3rd edition — Joshua Bloch](https://books.google.com/books?vid=ISBN9780134685991)
* [dev.java learning tutorials](https://dev.java/learn/)
* [Java SE 25 API Specification](https://docs.oracle.com/en/java/javase/25/docs/api/)

### Python

* [Introduction to Computation and Programming Using Python, 2nd edition — John V. Guttag](https://mitpress.mit.edu/9780262529624/introduction-to-computation-and-programming-using-python/)
* [Data Structures and Algorithms in Python — Michael T. Goodrich, Roberto Tamassia, Michael H. Goldwasser](https://www.wiley.com/en-us/Data+Structures+and+Algorithms+in+Python-p-9781118290279)
* [Problem Solving with Algorithms and Data Structures using Python, 3rd edition — Brad Miller and David Ranum](https://runestone.academy/ns/books/published/pythonds3/index.html)
* [Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
* [Think Python, 3rd edition — Allen B. Downey](https://greenteapress.com/wp/think-python-3rd-edition/)
* [Fluent Python, 2nd edition — Luciano Ramalho](https://www.oreilly.com/library/view/fluent-python-2nd/9781492056355/)
* [The Python Tutorial](https://docs.python.org/3/tutorial/)

## License

This repository is licensed under the Apache License 2.0. See [LICENSE](./LICENSE).
