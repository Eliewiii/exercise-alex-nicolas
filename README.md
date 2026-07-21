# Exercise Alex and Nicolas

![Python](https://img.shields.io/badge/python-3.12+-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pydantic](https://img.shields.io/badge/Pydantic-Validation-e92063?style=for-the-badge)
![Pytest](https://img.shields.io/badge/Pytest-Testing-0A9EDC?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Ruff](https://img.shields.io/badge/Linter-Ruff-FCC21B?style=for-the-badge)
![Pyright](https://img.shields.io/badge/Types-Pyright-3178C6?style=for-the-badge)
<!-- ![CI Workflow](https://img.shields.io/github/actions/workflow/status/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>/ci.yml?branch=main&style=flat-square) -->


<!-- Summary -->

---

## 🚀 Quickstart

### Prerequisites

* **Python 3.12+**
* `git`

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Eliewiii/exercise-alex-nicolas.git
   cd exercise-alex-nicolas
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install the package in editable mode:**
   ```bash
   pip install -e .
   ```

---

## 🛠️ Usage

### Running the Pipeline

You can execute the main processing module directly from the command line in the activated venv:

<!-- ```bash
python main.py --data-path data/telemetry_input.csv
``` -->

### Running Tests & Quality Checks

Run the full test suite using `pytest`:

```bash
pytest
```

---

## 🧠 Physical & Domain Assumptions

<!-- TODO -->
---

## 🏗️ Architecture & Workflow

<!-- ```text
[ Raw Telemetry ] ──► [ Ingestion & Schema Validation ] ──► [ Boundary Cleaning ] 
                                                                    │
[ Final Output Matrix ] ◄── [ Post-Processing ] ◄── [ Interpolation ] ◄┘
``` -->

### Pipeline Steps Overview
<!-- TODO -->
---

## ⚙️ Configuration

<!-- TODO -->
---

## 📁 Repository Structure

<!-- ```text
.
├── src/
│   ├── schemas/              # Pydantic schemas & configuration models
│   ├── asset_registry.py     # Hardware specification registry
│   ├── cleaning_strategies.py # Vectorized cleaning logic & dispatch
│   ├── data_loader.py        # Ingestion boundary
│   ├── pipeline.py           # Orchestration engine
│   └── main.py               # CLI Entry point
├── tests/                    # Pytest suite
├── pyproject.toml            # Dependencies and tool configurations
└── README.md
``` -->

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.