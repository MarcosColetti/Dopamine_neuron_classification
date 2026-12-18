# Exploring putative dopamine neurons in the rat midbrain

Do units inhibited by apomorphine cluster together based on their firing patterns and spike waveforms?

I recorded extracellular activity in the ventral tegmental area (VTA) and substantia nigra pars compacta (SNc) of six rats. After spike sorting and manual curation in Phy, I used Python to compare the units with a recorded response to apomorphine against the rest of the recordings.

[Open the analysis notebook](notebooks/DA%20neurons%20identification%20-%20curated_data_2025.ipynb) · [Single-unit data](data/data_neurons.csv)

![Peak-to-peak duration versus peak–trough ratio. Colors show UMAP and K-means clusters. Black crosses mark inhibited units and black squares mark units without inhibition.](figures/waveform.png)

*Adapted from Figure 3A of our SAN 2024 poster, Temporal Dynamics of Dopaminergic Neurons During Self-Paced Actions. Colors show the UMAP and K-means groups in the current dataset. Crosses mark units inhibited by apomorphine and squares mark those without inhibition.*

## What I found

Of the 548 units in the table, 457 passed the quality checks. I used 11 measures of spike timing, waveform shape and spectral power to group them.

Cluster 1 (green) contains **10 of the 12 units labeled as inhibited** and none of the five units without inhibition. Of the 129 units in this cluster, 118 have an unknown response and one showed increased activity.

I could not confirm whether I reviewed all nine references flagged during curation. Excluding them leaves three of four inhibited units in Cluster 1. All four came from the same rat. The binary references cover only the VTA, so the results tell us little about the SNc.

## Comparing the methods

![PCA, t-SNE and UMAP crossed with K-means, agglomerative clustering and DBSCAN. Gray points represent noise.](figures/clusters.png)

I fitted each method in three dimensions. The panels show two. Gray points represent DBSCAN noise.

[UMAP with K-means](figures/umap.png) ranked first using the 2025 scoring rule, which combines silhouette and Calinski–Harabasz with agreement with the response codes (ARI and AMI). The notebook also reports Davies–Bouldin and Dunn. With the flagged references excluded, PCA with K-means ranks slightly higher.

I then chose the cluster containing the most inhibited units. Because the same responses informed both decisions, I treat this group as a candidate for further study. The counts describe these recordings and cannot establish predictive accuracy.

## Run the notebook

From the repository root, use a Python 3.12 environment.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab notebooks
```

Run all cells in order. The notebook reads the included CSV, regenerates the figures and writes the curation log and comparison tables to `results/`. The original response codes are preserved.
