# 🧬 RNA Folding Lab

**An interactive platform for RNA secondary structure prediction and visualization.**

RNA Folding Lab combines a browser-based interface with a Python-based prediction tool to explore RNA secondary structures and visualize prediction results.

---

## ✨ Overview

RNA Folding Lab is designed to make RNA secondary structure prediction more accessible through an interactive web interface and computational tools.

The project brings together frontend visualization and a Python prediction workflow powered by ViennaRNA.

## 🚀 Features

- **RNA Structure Prediction** — Python-based RNA secondary structure prediction.
- **Interactive Web Interface** — Browser-based interface for exploring the project.
- **Structure Visualization** — View RNA structure prediction outputs.
- **Prediction Results** — Store and access generated RNA result files.
- **Modular Architecture** — Separate client, server and shared components.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build Tool | Vite |
| Backend | Node.js, TypeScript |
| RNA Prediction | Python, ViennaRNA |
| Package Management | pnpm |

## 📁 Project Structure

```text
rna-folding-lab/
│
├── client/                 # Frontend application
├── server/                 # Backend application
├── shared/                 # Shared code and types
├── patches/                # Dependency patches
├── rna_results/            # Sample prediction outputs
│
├── rna_structure_predictor.py
├── requirements-rna.txt
├── package.json
├── pnpm-lock.yaml
├── vite.config.ts
├── README_RNA_PYTHON.md
└── STRUCTURE.md
```

## ⚙️ Getting Started

### Prerequisites

- Node.js
- pnpm
- Python 3
- ViennaRNA and its required dependencies

### 1. Clone the repository

```bash
git clone https://github.com/bhargavsainellore-ops/rna-folding-lab.git
cd rna-folding-lab
```

### 2. Install frontend dependencies

```bash
pnpm install
```

### 3. Set up Python dependencies

```bash
pip install -r requirements-rna.txt
```

### 4. Run the application

Check the available scripts in `package.json` and use the appropriate development command.

## 🧪 Python RNA Predictor

The repository includes a Python-based RNA secondary structure prediction tool:

```text
rna_structure_predictor.py
```

Python-specific setup and usage information is documented in [README_RNA_PYTHON.md](README_RNA_PYTHON.md).

## 📚 Documentation

- [Python RNA Predictor Guide](README_RNA_PYTHON.md)
- [Project Structure](STRUCTURE.md)

## 🔮 Future Improvements

- Improve RNA structure visualization.
- Expand prediction analysis and result interpretation.
- Add support for additional RNA sequences and analysis workflows.
- Improve the overall user experience and accessibility.

## 👨‍💻 Project

**RNA Folding Lab**

An academic project exploring computational biology, RNA secondary structure prediction and interactive visualization.

## 📸 Screenshots

### Home Page
![RNA Folding Lab Home](images/home.png)

### 2D RNA Structure
![RNA 2D Structure](images/structure-2d.png)

### 3D RNA Visualization
![RNA 3D Visualization](images/structure-3d.png)

---

*Built with curiosity for computational biology and RNA research.*
