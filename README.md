# Theory of Computation

TypeScript implementations and formal reports covering finite automata construction, formal language parsing, Angluin's $L^*$ active learning algorithm, and regex-to-CFG/attribute grammar translation.

![TypeScript](https://img.shields.io/badge/TypeScript-5-0f172a?style=flat-square&logo=typescript&logoColor=3178c6)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-0f172a?style=flat-square&logo=nodedotjs&logoColor=339933)
![LaTeX](https://img.shields.io/badge/LaTeX-Reports-0f172a?style=flat-square&logo=latex&logoColor=008080)

---

## Overview

This repository consolidates formal languages and automata theory implementations into a single workspace, pairing executable TypeScript code with visual diagrams and LaTeX technical reports.

## Modules

| Directory | Topic | Highlights |
|---|---|---|
| [`lab2/`](lab2/) | Automata Construction | Glushkov NFA, DFA, and Alternating Finite Automaton (AFA) implementation (`lab2-tfl/lab2.ts`), SVG/TikZ diagrams, and PDF report (`lab2_tfl.pdf`) |
| [`lab4/`](lab4/) | Formal Language Parser | Parser implementation (`lab4-parser/lab4-tfl.ts`), interactive HTML visualization (`graphics.html`), and PDF report (`lab4_tfl.pdf`) |
| [`lstar-learning/`](lstar-learning/) | Angluin's $L^*$ Algorithm | Active DFA learning client (`lstar.ts`, `session.ts`, `main.ts`) interacting with a Minimally Adequate Teacher (MAT) oracle |
| [`regex-cfg-parser/`](regex-cfg-parser/) | Regex AST & Grammar Builder | Recursive regex parser with expression/string references, validator, Context-Free Grammar (`CFGBuilder`), and Attribute Grammar generator (`main.ts`) |

---

## Project Structure

```text
theory-of-computation/
├── lab2/
│   ├── lab2-tfl/          # Automata construction (TypeScript)
│   ├── img/               # NFA / DFA / AFA / Glushkov diagrams
│   └── lab2_tfl.pdf       # Formal report
├── lab4/
│   ├── lab4-parser/       # Parser + graphics.html visualization
│   ├── img/               # Test results
│   └── lab4_tfl.pdf       # Formal report
├── lstar-learning/
│   ├── lstar.ts           # Angluin's L* algorithm
│   ├── session.ts         # MAT oracle communication layer
│   └── main.ts
└── regex-cfg-parser/
    └── main.ts            # Regex AST, validator, CFG & attribute grammar builder
```

---

## Getting Started

Each module is self-contained and includes its own `package.json` and `tsconfig.json`.

### Prerequisites

- Node.js 18+ and npm

### Running a Module

```bash
git clone https://github.com/MathewPr/theory-of-computation.git
cd theory-of-computation

# Example: Regex AST & CFG Builder
cd regex-cfg-parser
npm install
npx ts-node main.ts
```

For `lstar-learning/`, start the Minimally Adequate Teacher (MAT) oracle service first, then run `npx ts-node main.ts`.
