# Exploring putative dopamine neurons in the rat midbrain

Do units inhibited by apomorphine cluster together based on their firing patterns and spike waveforms?

I recorded extracellular activity in the ventral tegmental area (VTA) and substantia nigra pars compacta (SNc) of six rats. After spike sorting and manual curation in Phy, I used Python to compare the units with a known response to apomorphine against the rest of the recordings.

[Open the analysis notebook](notebooks/DA%20neurons%20identification%20-%20curated_data_2025.ipynb) · [Single-unit data](data/data_neurons.csv)

![Peak-to-peak duration and firing rate by apomorphine response. Rings mark references flagged during curation.](figures/waveform.png)

## What I found

Of the 548 units in the table, 457 passed the quality checks. I used 11 measures of spike timing, waveform shape and spectral power to group them.

In the UMAP projection, agglomerative clustering placed **10 of the 12 inhibited units** in the same group. That group contained 125 units. Of the 125, only those 10 had a binary reference. When I set aside the units flagged during curation, three of the four remaining inhibited units still fell in that group.

All 17 units in the binary comparison came from VTA (12 inhibited and 5 without inhibition). One rat accounted for 13 of them. I would need recordings from more animals to tell whether this pattern generalizes, especially to SNc.

## Comparing the methods

![PCA, t-SNE and UMAP crossed with K-means, agglomerative clustering and DBSCAN. Gray points represent noise.](figures/clusters.png)

Each fit uses three dimensions. The panels show two. Colors identify clusters within each panel. Gray points show units DBSCAN left unassigned.

The original parameter search used the response codes. I treat the comparison as exploratory and leave the identity of untested units open. The notebook includes the curation steps, counts by animal and a check of how the DBSCAN radius affects the UMAP result.

## Run the notebook

From the repository root, use a Python 3.12 environment.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab notebooks
```

Run all cells in order. The notebook reads the included CSV, regenerates the figures and writes the curation log and comparison tables to `results/`. The original response codes are preserved.
