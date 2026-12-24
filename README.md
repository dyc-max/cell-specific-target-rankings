# How label resolution shapes the evaluation of cell-specific target rankings

**Yuchen Duan · Analysis materials v1.0.0**

This study asks when a benchmark can detect a correct match between a prediction and its cell type. The analyses cover target ranking in rheumatoid arthritis and inflammatory bowel disease, paired Broad and Sanger CRISPR screens of 147 cancer cell lines, simulations and a separate Alzheimer’s disease genetic network audit.

## Download and verify

Download [Analysis_Materials_v1.0.0.zip](https://github.com/dyc-max/cell-specific-target-rankings/releases/download/v1.0.0/Analysis_Materials_v1.0.0.zip) from the release assets. Extract it and run the following command in the extracted directory with Python 3.11 or later.

~~~
python -B -E -S tools/replay.py
~~~

SHA-256 of the analysis archive

~~~
87829da88d06552236944ac51f95847f1a8faa721659f362baa12ea048799e83
~~~

## Contents

- The data directory contains tables S01–S34, a figure map, a source workbook and example scores.
- The tools directory contains the ranking audit, paired contrasts and offline verification scripts.
- The evidence directory documents analysis decisions and selected results.

The checks use stored outputs. They do not retrain the models or reconstruct the raw single-cell atlases. The paired screens measure cell fitness. They cannot establish treatment effects in patients.

## Reuse

See [LICENSE.md](LICENSE.md) for the scope of CC BY 4.0 for original data and MIT for original code. Third-party rights remain with the original rights holders.
