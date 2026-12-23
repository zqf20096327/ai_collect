# Standard CS Books

A curated collection of PDF textbooks and reference materials covering core computer science subjects.

The repository contains 39 PDFs across 13 subject areas.

## Contents

### Table of contents

- [C Programming](#c-programming)
- [Compiler Design](#compiler-design)
- [Computer Networks](#computer-networks)
- [Computer Organization and Architecture](#computer-organization-and-architecture)
- [Data Structures and Algorithms](#data-structures-and-algorithms)
- [Databases](#databases)
- [Deep Learning](#deep-learning)
- [Digital Logic](#digital-logic)
- [Discrete Mathematics](#discrete-mathematics)
- [Engineering Mathematics](#engineering-mathematics)
- [Machine Learning](#machine-learning)
- [Operating Systems](#operating-systems)
- [Theory of Computation](#theory-of-computation)

### C Programming

- [C: The Complete Reference, 4th Edition](<./C Programming/C The Complete Reference 4th Ed Herbert Schildt.pdf>) - Herbert Schildt
- [The C Programming Language, 2nd Edition](<./C Programming/The_C_Programming_Language_(2nd_Edition_Ritchie_Kernighan).pdf>) - Brian W. Kernighan and Dennis M. Ritchie

### Compiler Design

- [Compilers: Principles, Techniques, and Tools](<./Compiler Design/Alfred-V.-Aho-Monica-S.-Lam-Ravi-Sethi-Jeffrey-D.-Ullman-Compilers-Principles-Techniques-and-Tools-Pearson_Addison-Wesley-2007.pdf>) - Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman

### Computer Networks

- [Computer Networks](<./Computer Networks/Andrew S. Tanenbaum - Computer Networks.pdf>) - Andrew S. Tanenbaum
- [Computer Networking: A Top-Down Approach](<./Computer Networks/Computer Networking _ Kurose Ross.pdf>) - Jim Kurose and Keith Ross
- [Data and Computer Communications](<./Computer Networks/Data and computer communications - William Stallings.pdf>) - William Stallings
- [Data Communications and Networking, 5th Edition](<./Computer Networks/Data-Communications-and-Network-5e-FOROUZAN.pdf>) - Behrouz A. Forouzan
- [Computer Networks: A Systems Approach](<./Computer Networks/computer-networks-peterson-davie.pdf>) - Larry L. Peterson and Bruce S. Davie

### Computer Organization and Architecture

- [Computer Organization](<./Computer Organization and Architecture/COA - Carl Hamacher.pdf>) - Carl Hamacher
- [Computer System Architecture](<./Computer Organization and Architecture/COA - Morris Mano.pdf>) - M. Morris Mano
- [Computer Architecture: A Quantitative Approach](<./Computer Organization and Architecture/Computer Architecture - HENNESSY PATTERSON .pdf>) - John L. Hennessy and David A. Patterson
- [Computer Organization and Architecture, 10th Edition](<./Computer Organization and Architecture/Computer Organization and Architecture 10th edition - William Stallings.pdf>) - William Stallings

### Data Structures and Algorithms

- [Introduction to Algorithms, 3rd Edition](<./Data Structures and Algorithms/Algorithms-3rd Edition-CLRS.pdf>) - Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein
- [Data Structures and Algorithms Made Easy](<./Data Structures and Algorithms/Data Structures and Algorithms - NARASIMHA.pdf>) - Narasimha Karumanchi
- [Data Structures, Algorithms, and Applications in C++](<./Data Structures and Algorithms/Data-Structure-Algorithms-Sartaj Sahni.pdf>) - Sartaj Sahni

### Databases

- [A Relational Model of Data for Large Shared Data Banks](<./Databases/Boyce Codd Research Paper.pdf>) - E. F. Codd
- [Database System Concepts](./Databases/Korth.pdf) - Abraham Silberschatz, Henry F. Korth, and S. Sudarshan
- [Fundamentals of Database Systems](./Databases/Navathe.pdf) - Ramez Elmasri and Shamkant B. Navathe
- [Database Management Systems, 3rd Edition](<./Databases/Raghu Ramakrishnan - Database Management Systems 3rd Edition.pdf>) - Raghu Ramakrishnan and Johannes Gehrke
- [Database and Knowledge-Base Systems](./Databases/Ullman.pdf) - Jeffrey D. Ullman

### Deep Learning

- [Deep Learning](<./Deep Learning/Deep Learning - Goodfellow.pdf>) - Ian Goodfellow, Yoshua Bengio, and Aaron Courville
- [Understanding Deep Learning](<./Deep Learning/Simon J.D. Prince. Understanding Deep Learning.pdf>) - Simon J. D. Prince

### Digital Logic

- [Digital Logic and Computer Design, 2nd Edition](<./Digital Logic/Digital Logic And Computer Design By M. Morris Mano (2nd Edition).pdf>) - M. Morris Mano
- [Digital Electronics](<./Digital Logic/Digital-Electronics-RP Jain.pdf>) - R. P. Jain
- [Digital Fundamentals](<./Digital Logic/DIGITAL_ELECTRONICS-by-Flyod.pdf>) - Thomas L. Floyd

### Discrete Mathematics

- [Discrete Mathematics and Its Applications](<./Discrete Mathematics/DM - Kenneth Rosen.pdf>) - Kenneth H. Rosen
- [Discrete Mathematics: An Open Introduction](<./Discrete Mathematics/DM - Oscar Levin.pdf>) - Oscar Levin
- [Discrete and Combinatorial Mathematics](<./Discrete Mathematics/Grimaldi - discrete mathematics.pdf>) - Ralph P. Grimaldi
- [Logic in Computer Science](<./Discrete Mathematics/LogicInCS - Huth Ryan.pdf>) - Michael Huth and Mark Ryan

### Engineering Mathematics

- [Linear Algebra and Its Applications, 5th Edition](<./Engineering Mathematics/David C Lay - Linear Algebra and its Applications 5th Edition.pdf>) - David C. Lay
- [Introduction to Linear Algebra, 5th Edition](<./Engineering Mathematics/Ed 5 Introduction to Linear Algebra - Gilbert Strang.pdf>) - Gilbert Strang

### Machine Learning

- [Pattern Recognition and Machine Learning](<./Machine Learning/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf>) - Christopher M. Bishop
- [Bayesian Reasoning and Machine Learning](<./Machine Learning/David Barber - Bayesian Reasoning and ML.pdf>) - David Barber

### Operating Systems

- [Operating System Concepts, 8th Edition](<./Operating Systems/OS_8th_Edition-GALVIN.pdf>) - Abraham Silberschatz, Peter Baer Galvin, and Greg Gagne
- [Operating Systems: Internals and Design Principles](<./Operating Systems/William Stallings - Operating Systems.pdf>) - William Stallings

### Theory of Computation

- [Automata and Computability](<./Theory of Computation/Dexter_C._Kozen_-_Automata_and_Computability.pdf>) - Dexter C. Kozen
- [Introduction to Automata Theory, Languages, and Computation](<./Theory of Computation/Hopcroft-Motwani-Ullman-2001.pdf>) - John E. Hopcroft, Rajeev Motwani, and Jeffrey D. Ullman
- [Introduction to the Theory of Computation, 3rd Edition](<./Theory of Computation/Introduction to the Theory of Computation 3rd Edition - Sipser.pdf>) - Michael Sipser
- [An Introduction to Formal Languages and Automata](<./Theory of Computation/Peter Linz.pdf>) - Peter Linz

## Using this collection

Open a subject link above to browse its PDF files. If a file has not downloaded locally, use Git to clone the repository with Git LFS support:

```bash
git clone https://github.com/hrupam/standard-cs-books.git
cd standard-cs-books
git lfs pull
```

## Repository maintenance

- `file_list_generator.bat` generates `file_list.txt` containing paths for the repository contents.
- `push_daily.bat` creates a dated commit and pushes repository changes.
- PDF files are tracked with Git LFS.

## Copyright

This repository is for educational reference. All rights belong to their respective authors and publishers. Remove or obtain permission for any material you are not authorized to use or distribute.
