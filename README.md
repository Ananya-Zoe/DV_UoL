# Women's health publication trends, 2000–2025

[DV_CW1.ipynb](DV_CW1.ipynb) explores how publication counts changed across six topics in PubMed records. It covers menopause, endometriosis, polycystic ovary syndrome (PCOS), dysmenorrhea, heavy menstrual bleeding and adenomyosis.

![Annual publication counts by topic](figures/03_topic_trends.png)

The [six charts](figures/) show annual counts, topic shares and how often topics occur together. A record can match several search terms and count towards multiple topics. The overall total counts each record once. These counts reflect search results and cannot establish disease prevalence.

## Merge the dataset before running the notebook

The [dataset folder](dataset/) contains **85 numbered pieces of one compressed CSV**. Merge all 85 in order before starting Jupyter. Individual pieces cannot be opened as CSV files.

With Git LFS installed, download the project and all parts from a terminal.

```sh
git lfs install
git clone https://github.com/Ananya-Zoe/DV_UoL.git
cd DV_UoL
git lfs pull
```

If you already cloned the repository, run `git lfs pull` from the updated project folder. Allow about 7 GB of free space for the download, Git LFS cache and extracted CSV.

Save the following as `merge_dataset.py` beside `DV_CW1.ipynb` and run `python merge_dataset.py` from that folder. It merges and decompresses the parts in one pass, checks the original file's SHA-256 checksum and leaves any existing CSV untouched.

```python
from pathlib import Path
import hashlib
import zlib

output = Path("key_pubmed.csv")
if output.exists():
    raise SystemExit(f"{output} already exists. Move it before rebuilding.")

parts = [Path(f"dataset/key_pubmed.csv.gz.part{i:03}") for i in range(1, 86)]
for i, part in enumerate(parts, 1):
    expected = 16_777_216 if i < 85 else 12_854_324
    if not part.is_file() or part.stat().st_size != expected:
        raise SystemExit(f"Missing or incomplete {part}. Run git lfs pull and retry.")

decoder = zlib.decompressobj(16 + zlib.MAX_WBITS)
digest = hashlib.sha256()
with output.open("xb") as csv:
    try:
        for part in parts:
            with part.open("rb") as source:
                for block in iter(lambda: source.read(262144), b""):
                    data = decoder.decompress(block)
                    digest.update(data)
                    csv.write(data)
        csv.flush()
        if not decoder.eof or decoder.unused_data or digest.hexdigest() != (
            "fa9408b37cb1569eca2b3f1a1f212749ba6de2c6768f8a5f1b5173a2d7595ba5"
        ):
            raise ValueError("Dataset verification failed. Check the downloaded parts.")
    except BaseException:
        csv.close()
        output.unlink()
        raise
print("Verified key_pubmed.csv. You can now run the notebook.")
```

The resulting `key_pubmed.csv` is about 3.4 GB. If you already have the original CSV from version 1 of [Shanti Brodnick's Women's Health PubMed dataset](https://www.kaggle.com/datasets/shanti33/womens-health-pubmed-dataset-1786-2026), place it beside the notebook and skip the merge.

## Run the analysis

From the project folder, run these commands in your Python environment.

```sh
python -m pip install -r req.txt
jupyter lab DV_CW1.ipynb
```

Run all cells in order to regenerate the charts in `figures/`. Clear notebook outputs before committing to avoid sharing sample records.
