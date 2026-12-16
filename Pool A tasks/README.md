# AI-101 ML Assignment — Three Data Modalities (Pool A: A2 and A3)

| Name | Roll No. (SAP ID) | Section |
|---|---|---|
| Muhammad Sami | 70176948 | C |

Instructor: Dr. Muhammad Awais, The University of Lahore. Seed used everywhere: 42.

| Task | Notebook | Report (PDF) | LaTeX source |
|---|---|---|---|
| A2 Concrete Strength | `A2_Concrete_Strength/A2_notebook.ipynb` | `A2_Concrete_Strength/report/70176948_A2_Report.pdf` | `A2_Concrete_Strength/report/source/` |
| A3 Dry Bean | `A3_Dry_Bean/A3_notebook.ipynb` | `A3_Dry_Bean/report/70176948_A3_Report.pdf` | `A3_Dry_Bean/report/source/` |

Figures and notebook-output screenshots are in each task's `figures/` folder; numeric results in `results/*.json`.

## How to run
```bash
pip install -r requirements.txt
cd A2_Concrete_Strength && jupyter nbconvert --to notebook --execute --inplace A2_notebook.ipynb
cd ../A3_Dry_Bean && jupyter nbconvert --to notebook --execute --inplace A3_notebook.ipynb
```
Datasets download automatically (see each `data/README.md`). Replace `<username>` in the report header with your GitHub username before submitting.
