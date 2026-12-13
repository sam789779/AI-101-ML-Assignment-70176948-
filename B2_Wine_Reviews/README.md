# AI101-ML-Assignment-70176948

| Field | Value |
|---|---|
| Name | Muhammad Sami |
| Roll No. (SAP ID) | 70176948 |
| Section | C |
| Course | AI-101 Introduction to AI, The University of Lahore (Dr. Muhammad Awais) |

## Tasks attempted
| Pool | Task | Notebook | Report |
|---|---|---|---|
| B | B2 Wine critic scores | `B2_Wine_Reviews/B2_notebook.ipynb` | `B2_Wine_Reviews/report/70176948_B2_Report.pdf` |
| B | B3 Clothing review ratings | `B3_Clothing_Reviews/B3_notebook.ipynb` | `B3_Clothing_Reviews/report/70176948_B3_Report.pdf` |

Run screenshots of each executed notebook: `report/Run_Screenshots.pdf` in each task folder.
Pools A and C are not part of this repository yet.

## How to run
```bash
pip install -r requirements.txt
cd B2_Wine_Reviews && jupyter nbconvert --to notebook --execute --inplace B2_notebook.ipynb   # about 13 min on 1 CPU core
cd ../B3_Clothing_Reviews && jupyter nbconvert --to notebook --execute --inplace B3_notebook.ipynb   # about 6 min
```
Data is downloaded automatically by the notebooks (public GitHub copies of the Kaggle CSVs, kagglehub as fallback).
Seed 42 everywhere. Numbers used in the reports are saved in `results/*.json`.
Report LaTeX sources are in `report/source/` (replace `USERNAME` in the header with your GitHub username and recompile with pdflatex).

See `AI_DISCLOSURE.md` for the AI-use statement.
