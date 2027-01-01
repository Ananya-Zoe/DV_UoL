# Women's health publication trends, 2000–2025

[DV_CW1.ipynb](DV_CW1.ipynb) explores how publication counts changed across six topics in PubMed records. It covers menopause, endometriosis, polycystic ovary syndrome (PCOS), dysmenorrhea, heavy menstrual bleeding and adenomyosis.

![Annual publication counts by topic](figures/03_topic_trends.png)

The [six charts](figures/) show annual counts, topic shares and how often topics occur together. A record can match several search terms and count towards multiple topics. The overall total counts each record once. These counts reflect search results and cannot establish disease prevalence.

## Run the analysis

1. Download version 1 of [Shanti Brodnick's Women's Health PubMed dataset](https://www.kaggle.com/datasets/shanti33/womens-health-pubmed-dataset-1786-2026). Alternatively, download `key_pubmed.csv.gz` from this repository, where it is stored using Git LFS. Extract `key_pubmed.csv` beside the notebook. The uncompressed CSV is approximately 3.4 GB.
2. From the project folder, run the following commands in a Python environment.

   ```sh
   python -m pip install -r req.txt
   jupyter lab DV_CW1.ipynb
   ```

3. Run all cells in order to regenerate the charts in `figures/`.

The dataset and coursework report are excluded from this repository. Clear notebook outputs before committing to avoid sharing sample records.
