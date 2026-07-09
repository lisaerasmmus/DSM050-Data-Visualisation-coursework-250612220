#AI Governance
#A visual audit of 200 global AI governance documents


## Dataset

Worldwide AI Ethics (WAIE) — Corrêa, N.K. *et al.* (2023) "Worldwide AI ethics:
a review of 200 guidelines and recommendations for AI governance", *Patterns*, 4(10),
100857. DOI: [10.1016/j.patter.2023.100857](https://doi.org/10.1016/j.patter.2023.100857)

- 200 AI-governance documents × 18 metadata fields.
- Licence: CC-BY-NC 4.0 (attribution given; non-commercial academic use).
- The raw file is bundled unmodified in data/ for full reproducibility. 

# Reproducing the analysis

# 1. Install dependencies
pip install pandas numpy matplotlib seaborn scipy pyarrow


# 2.Run the notebook top-to-bottom (regenerates all figures inline)
jupyter notebook DSM050_AI_Ethics_Analysis.ipynb

A fresh top-to-bottom run reproduces all seven figures from data/waie_data_raw.parquet.
