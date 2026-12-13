# AI/ML for Drug Discovery and Cheminformatics

Coursework, notebooks, datasets, and utilities for the **60-Day AI/ML for Drug Discovery and Cheminformatics** learning track.

## Repository Structure

```text
.
├── docs/
│   └── 60-Day_of_Drug_discovery_course.pdf
├── modules/
│   └── module-01/
│       ├── 01-python-basics/
│       │   └── Day_02_Introduction_to_python.ipynb
│       ├── 02-numpy/
│       │   └── NumPy_for_Drug_Discovery.ipynb
│       └── 03-pandas/
│           ├── Pandas_Molecular_Data_Live.ipynb
│           ├── Pandas_Molecular_Data_Live_with_outputs.ipynb
│           ├── library_info.csv
│           └── molecules_raw.csv
├── scripts/
│   └── check_claude_api.py
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

1. **Launch Jupyter** from the repository root or open any notebook under `modules/` in VS Code / JupyterLab.
2. **Environment variables** (optional, for API utilities): create a `.env` file in the repository root with your keys (for example, `ANTHROPIC_API_KEY`). `.env` is ignored by Git.
3. **Verify Claude API access** (optional):

   ```bash
   python scripts/check_claude_api.py
   ```
