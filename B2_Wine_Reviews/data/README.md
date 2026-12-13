# B2 data
The notebook downloads the data automatically (no manual download, no Kaggle login):
`winemag-data-130k-v2.csv` (WineEnthusiast reviews, Kaggle `zynicide/wine-reviews`) from the
public TidyTuesday GitHub copy. Fallback: `kagglehub.dataset_download("zynicide/wine-reviews")`.
The CSV is git-ignored (53 MB).
