# 🧬 RNA Folding Lab

### An Interactive RNA Secondary Structure Prediction & Visualization Platform

RNA Folding Lab is an interactive computational biology project designed to explore RNA sequences, examine predicted secondary structures, and visualize molecular structures through an intuitive web interface.

The project combines web technologies, Python-based computation, and 3D visualization to make RNA structure exploration more accessible.

**React · TypeScript · Python · Three.js · Vite · Express**

---

## 🌟 Project Overview

RNA molecules play an important role in biological processes. Their structure influences how they function and interact.

RNA Folding Lab provides an interactive environment where users can enter RNA sequences and explore their structural representations and analysis results.

The project brings together a web-based interface, computational components, and visual representations to support learning and experimentation in RNA structure analysis.

## ✨ Key Features

- **RNA Sequence Input:** Enter RNA sequences for structural exploration.
- **2D Structure Visualization:** View RNA secondary structure representations.
- **3D Molecular Visualization:** Explore a 3D representation of the structure.
- **Dot-Bracket Notation:** View the structural representation in dot-bracket format.
- **Sequence Analysis:** Examine metrics such as GC content, base pairs, hairpins, and unpaired bases.
- **Interactive Interface:** Navigate the application through a user-friendly web interface.

## 📸 Screenshots

### Home Page
![RNA Folding Lab Home Page](images/home.png)

### RNA 2D Structure
![RNA 2D Structure](images/structure-2d.png)

### RNA 3D Visualization
![RNA 3D Visualization](images/structure-3d.png)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| TypeScript | Type-safe application development |
| Vite | Development server and build tool |
| Tailwind CSS | Styling |
| Three.js | 3D visualization |
| Express.js | Backend server |
| Python | Computational components |
| Node.js | JavaScript runtime |

---

## 📁 Project Structure

```text
rna-folding-lab/
│
├── client/                  # Frontend application
│   └── src/
│       ├── components/      # Reusable UI components
│       ├── pages/           # Application pages
│       └── ...
│
├── server/                  # Backend application
│
├── shared/                  # Shared application code
│
├── rna_results/             # RNA-related results and data
│
├── images/                  # Project screenshots
│   ├── home.png
│   ├── structure-2d.png
│   └── structure-3d.png
│
├── rna_structure_predictor.py
├── requirements-rna.txt
├── package.json
├── pnpm-lock.yaml
├── STRUCTURE.md
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- pnpm
- Python 3
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/bhargavsainellore-ops/rna-folding-lab.git
```

### 2. Navigate to the Project

```bash
cd rna-folding-lab
```

### 3. Install Dependencies

```bash
pnpm install
```

### 4. Start the Development Server

```bash
pnpm dev
```

Open the local URL displayed in your terminal to access the application.

### 5. Build the Project

```bash
pnpm build
```

### 6. Run the Production Build

```bash
pnpm start
```

---

## 🐍 Python Components

The repository also includes Python-based computational components.

Relevant files:

- `rna_structure_predictor.py` — RNA structure prediction script.
- `requirements-rna.txt` — Python dependency list.

To install the Python dependencies:

```bash
pip install -r requirements-rna.txt
```

The Python predictor is included as a separate project component. Its integration with the web application's prediction workflow should be verified before assuming that the web interface invokes it directly.

---

## 🧪 Project Validation

RNA Folding Lab is an experimental learning and development project.

Predicted structures and analysis metrics should be validated against established RNA structure prediction tools and biological reference data before being used for scientific conclusions.

---

## 🔮 Future Improvements

- Improve RNA structure prediction and validation.
- Integrate the Python prediction workflow with the web application.
- Add support for larger RNA sequences.
- Improve 2D and 3D structure visualization.
- Add export options for predicted structures and analysis results.
- Enhance prediction evaluation and performance.

---

## 🎯 Project Goal

The goal of RNA Folding Lab is to combine computational biology and interactive visualization into a platform that makes exploring RNA structures easier and more engaging.

---

## 🤝 Contributors

Developed collaboratively as a team project.

---

⭐ If you find this project interesting, feel free to explore the repository!
