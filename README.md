# Exploring putative dopamine neurons in the rat midbrain

Do units inhibited by apomorphine cluster together based on their firing patterns and spike waveforms?

I recorded extracellular activity in the ventral tegmental area (VTA) and substantia nigra pars compacta (SNc) of six rats. After spike sorting and manual curation in Phy, I used Python to compare the units with a known response to apomorphine against the rest of the recordings.

[Open the analysis notebook](notebooks/DA%20neurons%20identification%20-%20curated_data_2025.ipynb) · [Single-unit data](data/data_neurons.csv)

![Peak-to-peak duration versus peak–trough ratio. Colors show UMAP and K-means clusters. Black crosses mark inhibited units and black squares mark units without inhibition.](figures/waveform.png)

*Adapted from Figure 3A of our SAN 2024 poster, Temporal Dynamics of Dopaminergic Neurons During Self-Paced Actions. Colors show the UMAP and K-means groups in the current dataset. Crosses mark units inhibited by apomorphine and squares mark those without inhibition.*

## What I found

Of the 548 units in the table, 457 passed the quality checks. I used 11 measures of spike timing, waveform shape and spectral power to group them.

**10 of the 12 inhibited units** fall in Cluster 1 (green). Seven of them were flagged during curation. The other 119 units in that cluster have no binary reference, so I left their identity open.

All 17 units in the binary comparison came from VTA (12 inhibited and 5 without inhibition). One rat accounted for 13 of them. I would need recordings from more animals to tell whether this pattern generalizes, especially to SNc.

## Comparing the methods

![PCA, t-SNE and UMAP crossed with K-means, agglomerative clustering and DBSCAN. Gray points represent noise.](figures/clusters.png)

Each fit uses three dimensions. The panels show two. The UMAP and K-means panel uses the same colors as the waveform plot above. Other panels use their own labels. Gray points show units DBSCAN left unassigned.

The original parameter search used the response codes. I therefore treat the comparison as exploratory. The notebook includes the curation steps, counts by animal and a check of how the DBSCAN radius affects the UMAP result.

## Run the notebook

From the repository root, use a Python 3.12 environment.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab notebooks
```

Run all cells in order. The notebook reads the included CSV, regenerates the figures and writes the curation log and comparison tables to `results/`. The original response codes are preserved.
